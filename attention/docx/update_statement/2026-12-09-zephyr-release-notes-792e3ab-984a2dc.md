# Zephyr `prot_810_zephyr` 版本发布说明

## 1. 版本范围

| 项 | 内容 |
|---|---|
| 仓库 / 分支 | `zephyr` / `prot_810_zephyr` |
| 起始基线 | `792e3ab634acab18a09baf9bd9abf6beccd9cb07`（2026-12-07） |
| 结束提交 | `857b25250ba44e7ff47c8bcf065d907fc485f1a6`（2026-12-09） |
| 覆盖改动 | 12 笔非合并提交（Jc Shi 7 笔、Eunice 3 笔、cyyang 2 笔），归为 4 组；另有 1 笔合并提交（MR !709） |
| 改动文件 | 8 个，`+951 / -194` |
| 同期其他提交 | 无 |

本区间紧接上一份《2026-12-03-zephyr-release-notes-d32eabe-96953d.md》：起点 `792e3ab` 即该说明附录 B 中列出的 LS1028 I2C 引脚修正提交。改动集中在 OTBN 委派会话预算、APB TRNG 采样机制（中断 → `k_timer` 轮询）、`lsqsh` SoC 设备树的 `simple-bus` 拼写修正，以及新增 `prot_soc0` 型号的 SoC 级 DTSI。

## 2. 重点特性摘要

- **OTBN 委派会话预算**：代理请求在会话获取阶段增加可配置预算（默认 2000 ms），超时快速失败并返回超时错误。
- **APB TRNG 采样机制**：提高生成随机数质量。
- **`lsqsh.dtsi`**：`soc` 的 `"simpe-bus"` 改为 `"simple-bus"`，SoC 总线被正确识别为简单总线。
- **新增 `prot_soc0.dtsi`**。

## 3. 组件改动明细

### 3.1 APB TRNG 驱动：中断 → k_timer 采样

对应提交：`56e1f4c7d0a`（Use the k_timer solution）、`542acc0f450`（Fix the busywait path），经 MR !709 合入。

**采样机制**

| 项 | 旧实现（`792e3ab`） | 新实现（`984a2dc`） |
|---|---|---|
| 采样触发 | TRNG `MATCH` 中断：ISR 读取 16 位样本入池，随后 `FSM_RST` 脉冲 | `k_timer` 每 100 µs 轮询 `trng_out`，`MATCHED` 置位时读取 16 位样本入池 |
| 中断配置 | `IRQ_CONNECT` + `irq_enable`，`intr_msk` 使能 `MATCH`/`NO_FOUND`/`LOCK` | 不使用中断，`intr_msk = 0U` |
| 管道满 | ISR 关闭 `MATCH` 中断 | 置 `timer_paused` 并 `k_timer_stop()` |
| 恢复 | `get_entropy()` 每轮重新使能 `MATCH` 中断 | 消费者取到数据后调用 `trng_resume_timer()`：管道有 ≥2 字节空间时重启定时器 |
| 预热 | 无 | `SYS_INIT(..., POST_KERNEL, 0)` 启动定时器，首次超时为 20 ms + 1 tick |
| busywait | 关 `MATCH` 中断 + `irq_lock()`，轮询 `intr_raw`，每样本 `FSM_RST`；200 ms 超时返回 `-EIO` | 直接轮询 `trng_out.MATCHED`，跳过与上一份相同的样本，无超时，返回 `len` |

- `struct entropy_ls_apb_trng_data` 新增 `struct k_timer timer`、`struct k_spinlock timer_lock`、`bool timer_paused`；`timer_lock` 保护暂停标志与管道写入/重启之间的竞争。
- 定时器回调 `ls_apb_trng_isr(struct k_timer *timer)` 保留原函数名：读 `trng_out`，`MATCHED` 未置位直接返回；置位则取 `[31:16]` 的 16 位样本，按 2 字节 `k_pipe_put(..., K_NO_WAIT)`；写不进则置 `timer_paused` 并停止定时器。
- `trng_init()` 不再设置中断掩码，只保留 `intr_clr = TRNG_IRQ_ALL` 的清零动作。
- 设备初始化仍在 `PRE_KERNEL_1`（`CONFIG_ENTROPY_INIT_PRIORITY`）；`k_timer_init()` / `k_timer_user_data_set()` 在设备初始化中完成，定时器启动移到 `POST_KERNEL`。
- `ls_apb_trng_get_entropy()` 仍按每轮 200 ms 等待管道数据，超时返回 `-ETIMEDOUT`。

**常量变化**

| 宏 | 旧值 | 新值 | 说明 |
|---|---|---|---|
| `TRNG_IRQ_MATCH/NO_MATCH/LOCK/NO_FOUND` | 4 个位定义 | 删除 | 由 `TRNG_OUT_MATCHED`（`trng_out` bit0）替代 |
| `CFG_RO1_DLY_SEL` | `0x00000002U` | `0x00000001U` | RO1 延迟线抽头改为与 RO0 相同的最小抽头 |
| `TRNG_POLL_TIMEOUT_MS` | `200U` | 删除 | 轮询超时机制移除 |
| `TRNG_BUSYWAIT_INTERVAL_US` | — | 引入后又在 `542acc0f450` 删除 | 原为 10 µs 忙等间隔 |
| `TRNG_SAMPLE_INTERVAL` | — | `K_USEC(100)` | 定时器采样周期 |
| `TRNG_WARMUP_MS` | — | `20U` | 上电预热时间 |

- `542acc0f450` 去掉 busywait 循环中的 `k_busy_wait(10 µs)`，新增 `previous` 变量跳过与上一份相同的 16 位样本，用于过滤 `trng_out` 在样本更新前保持同一值造成的重复读取。

**行为变化**

- 不再处理 `NO_FOUND` / `LOCK` 事件，也没有 FSM 复位脉冲；FSM 异常时表现为定时器持续跳过取样，由消费者侧 200 ms 超时暴露。
- busywait 路径不再返回 `-EIO`，也没有超时保护。
- DT 中 `trng0` 的 `interrupts` 属性保留，但驱动已不再使用（binding 中该属性非必需）。

### 3.2 `lsqsh.dtsi`：`simple-bus` 拼写修正

对应提交：`0f1d30026eb`（`fix_lslqsh_dtsi_simple_bus`）。

- `soc` 节点 `compatible = "simpe-bus"` 改为 `"simple-bus"`。
- 该拼写由 `14ae4bb3c3a`（lsqsh_evb / lsqsh_app_evb 板级引入）带入；`soc` 标签、`#address-cells`、`#size-cells`、`interrupt-parent` 及所有子节点地址均未改动。
- 修正后 `soc` 被 dtc 识别为简单总线，`simple_bus_reg` 检查开始生效。以 `984a2dc` 树的 `lsqsh_evb_cpu1.dts` 预处理后，按 Zephyr `dts.cmake` 参数（`-b 0 -E unit_address_vs_reg -Wno-unique_unit_address -Wunique_unit_address_if_enabled`，dtc 1.6.1）对比：

| 状态 | 告警 |
|---|---|
| 修正前（`simpe-bus`） | 4 条 `unique_unit_address_if_enabled`（clock-controller 与 reset-controller 同地址） |
| 修正后（`simple-bus`） | 上述 4 条 + 24 条 `simple_bus_reg` |

- 新增的 24 条 `simple_bus_reg` 指向既有节点：`interrupt-controller`、`rtc-timer`、`mbox`、`ipmi_kcs`、`host_bmc_container_{espi1,vuart1,pcc1,mmbi1}`、`smbus1`~`smbus16`，均为 “missing or empty reg/ranges property”。
- 两个版本均无 dtc error（退出码 0）。即：本提交把 compatible 拼写改对并启用了此前被跳过的检查，不会消除现有告警；这些告警属于既有节点命名/描述问题，需单独清理。linkedsemi 主分支的同内容提交 `11662ce659b` 的说明称 “unit-address warnings stop”，与上述实测不一致，建议以构建输出为准。
- `ls101x.dtsi:31` 仍有同样的 `"simpe-bus"` 拼写，不在本区间修改范围。

### 3.3 新增 `prot_soc0.dtsi`

对应提交：`984a2dc1137`（`add prot_soc0_dtsi`，新增 595 行）。

文件是 prot_soc0 型号的 SoC 级 DTSI，以 `riscv/linkedsemi/lsqsh.dtsi` 为基础，按 prot_soc0 的 no_use 窗口裁剪节点。

**节点裁剪**

| 类别 | 删除节点 | 备注 |
|---|---|---|
| UART | `uart4`、`uart6`~`uart12` | 0x40087c00、0x40088400~0x40089c00；`uart5` 保留 |
| I2C | `i2c8`~`i2c10`、`i2c15`、`i2c16`，及 `smbus8/9/10/15/16` | 0x40084c00~0x40085400、0x40086800/0x40086c00；`i2c11`~`i2c14` 保留 |
| I3C | `i3c8`、`i3c9`、`i3c10` | 0x40094c00~0x40095400；`i3c11`~`i3c14` 保留 |
| 其他 | `mdio2`、`pwm`、`cap`、`peci1/2`、`sdhci2`、`jtag2/3`、`sgpiom2` | — |
| BMC/带外 | `host_bmc_container_pcc1`、`host_bmc_container_mmbi1`、`espi2`、`lpc1`、`lpc2`、`ipmi_kcs` | — |

### 3.4 OTBN 委派会话获取预算

对应提交：`f8a0ed27756` … `977bc78225f`（7 笔，作者 Jc Shi）。

**新增 Kconfig**

| 配置 | 默认 | 范围 / 依赖 | 说明 |
|---|---|---|---|
| `LS_OTBN_DELEG_SESSION_TIMEOUT_MS` | 2000 | 100~60000，依赖 `LS_OTBN_DELEGATION_SERVER` | 服务端为单个代理请求获取本地 OTBN session 的最长等待 |
| `LS_OTBN_DELEG_SERVER_PRIORITY` | 2 | 依赖 `LS_OTBN_DELEGATION_SERVER` | 委派服务线程的抢占优先级 |

- `Kconfig.default` 重排为 General / common / client / server 四段；`Kconfig.mbedtls` 同步重排为 common / client / server，符号、默认值、`select` 和帮助文本不变。
- 预算只约束 session 获取：拿到 session 后，操作本身仍使用自己的命令超时；客户端 `otbn_deleg_call()` 的外层回复等待仍由 `LS_OTBN_REQUEST_TIMEOUT_MS` 约束。
- 默认值在区间内由 1000 ms 调整为 2000 ms（`a417bc03141`）；无 Kconfig 的裸库构建回退值同步为 2000 ms（`977bc78225f`）。

**新增 API**（`ls_otbn_config.h`，仅 `CONFIG_LS_OTBN_DELEGATION_SERVER` 下声明）

```c
void ls_otbn_deleg_budget_begin(uint32_t timeout_ms);
void ls_otbn_deleg_budget_end(void);
bool ls_otbn_deleg_budget_expired(void);
bool ls_otbn_deleg_budget_wait_ms(uint32_t *wait_ms);
```

- 预算按线程归属：只有打开预算的委派服务线程被约束，本地调用者仍使用默认 session 超时。
- `ls_otbn_session_acquire()` 在预算内按剩余时间等待 `otbn_lock`；预算耗尽后用零超时探测，锁空闲则继续操作，避免截断已开始的操作。

**行为变化**

- `server_handle()` 在每个代理 handler 前打开预算、结束后关闭；handler 失败且预算过期时返回 `LS_OTBN_ERR_TIMEOUT`，供客户端回退软件实现；handler 成功则保留结果。
- 修复 `ls_otbn_session_acquire()` 两条 post-lock 失败路径持有 `otbn_lock` 直接返回的问题：现在先解锁；owner 非空路径同时回滚 `current_obtn_firmware`。
- 服务线程优先级改由 `CONFIG_LS_OTBN_DELEG_SERVER_PRIORITY` 决定，并增加 `BUILD_ASSERT` 校验其小于 `CONFIG_NUM_PREEMPT_PRIORITIES`。

**注意**

- 预算只限制 session 获取，不限制操作时长；默认 2000 ms 用于在引擎被本地长操作（如 RSA keygen）占用时快速失败，而不是截断操作。
- 该逻辑只在服务端（`LS_OTBN_DELEGATION_SERVER`）编译；客户端行为不变。

## 4. 验证情况汇总

| 改动 | 验证方式 | 结论 / 备注 |
|---|---|---|
| APB TRNG `k_timer` 采样 | 代码静态审阅；区间内未附构建/上板记录 | 未验证 |
| TRNG busywait 路径 | 代码静态审阅；区间内未附构建/上板记录 | 未验证 |
| OTBN 委派会话预算 | 代码静态审阅；区间内未附构建/上板记录 | 未验证；建议在双核委派场景验证预算超时与 `LS_OTBN_ERR_TIMEOUT` 映射 |
| `simple-bus` 拼写 | `lsqsh_evb_cpu1.dts`（`984a2dc`）预处理 + dtc 1.6.1（Zephyr `dts.cmake` 参数）对比 | 无 error；修正后新增 24 条 `simple_bus_reg` 告警，4 条 `unique_unit_address_if_enabled` 不变 |
| `prot_soc0.dtsi` | 预处理 + dtlib 解析 | 解析失败：`undefined node label 'uart4'`；未构建 |

本区间未提供任何构建日志或上板验证记录，上述结论仅来自代码与 DTS 静态核对。TRNG 行为改动建议在 `lsqsh_evb` 上补充 `entropy_get_entropy()` 与 `ENTROPY_BUSYWAIT` 用例后再放行。

## 5. 已知限制与未验证项

- **`prot_soc0.dtsi` 当前不可用**：
  - 顶部先删除 `uart4/uart6/uart7`（第 6~8 行）、`cap`（第 40 行）、`i2c8/9/10`（第 19~21 行），随后又在第 360/365/370/375/413/417/421 行用 `&uart4/&uart6/&uart7/&cap/&i2c8/&i2c9/&i2c10` 配置这些节点。以 `857b252` 树预处理后交 dtlib 解析，首处错误为 `prot_soc0.dtsi:360: undefined node label 'uart4'`。
  - 即使去掉上述顶层删除，“only for prot_soc0” 段还会删除 `&cap`、`&i2c8/9/10` 消费者所引用的 pinctrl 节点，仍会留下悬空 phandle；使用前需要统一节点保留/裁剪策略。
  - 文件未被任何板级 DTS 引用（目标树 `git grep prot_soc0` 为空），未参与构建；`/omit-if-no-ref/` 与节点删除组合的效果未经编译验证。
- **TRNG 驱动**：
  - 不再处理 `NO_FOUND` / `LOCK` 事件；原 `FSM_RST` 脉冲随中断路径一并删除，驱动也没有硬件恢复路径；FSM 异常时只能靠消费者 `get_entropy()` 的 200 ms 超时暴露。
  - busywait 路径无超时保护，理论上可能无限自旋。
  - 定时器回调未对相邻样本去重（busywait 路径有去重）；若硬件在 MATCHED 保持期间重复返回同一值，定时器路径可能重复入池。
  - 100 µs 采样周期按 tick 向上取整，实际间隔受 `CONFIG_SYS_CLOCK_TICKS_PER_SEC` 限制：默认 100 Hz tick 时为 10 ms；仅当启用 `CONFIG_TICKLESS_KERNEL`（默认 tick 升到 10000）或显式提高 tick 频率时才接近 100 µs。
  - DT 的 `interrupts` 属性已无消费者，未在本次清理。
- **OTBN 委派预算**：
  - 默认值在区间内由 1000 ms 调整为 2000 ms，以最终 2000 ms 为准；Kconfig 范围 100~60000 ms。
  - 该预算只在 `LS_OTBN_DELEGATION_SERVER` 构建中生效，客户端和本地调用者行为不变。
  - 未做双核委派上板验证：本地长操作占用 OTBN 时，客户端是否按预期收到 `LS_OTBN_ERR_TIMEOUT` 并回退软件实现，尚未确认。
  - `ls_otbn_session_acquire()` 的 `otbn_lock` 泄漏修复为静态审阅，未上板验证。
- **`simple-bus`**：`ls101x.dtsi` 仍有同样的拼写错误；修正后暴露的 24 条 `simple_bus_reg` 告警属于既有节点，需另行清理或显式关闭对应检查。
- 本区间未提供 TRNG 的构建或上板验证记录。

## 6. 提交清单

### 6.1 APB TRNG（2 笔）

| 提交 | 说明 |
|---|---|
| `56e1f4c7d0a` | Use the k_timer solution |
| `542acc0f450` | Fix the busywait path |

### 6.2 OTBN 委派会话预算（7 笔）

| 提交 | 说明 |
|---|---|
| `f8a0ed27756` | soc: add otbn delegation session budget |
| `dabbf1936b8` | soc: regroup otbn mbedtls kconfig |
| `f333c8fbb51` | soc: declare otbn delegation budget api |
| `dc7f7d34234` | soc: bound otbn delegation session wait |
| `b46c8a067c5` | soc: report otbn budget expiry as timeout |
| `a417bc03141` | soc: raise otbn delegation budget default |
| `977bc78225f` | soc: raise otbn delegation budget fallback |

### 6.3 设备树（2 笔）

| 提交 | 说明 |
|---|---|
| `0f1d30026eb` | fix_lslqsh_dtsi_simple_bus |
| `984a2dc1137` | add prot_soc0_dtsi |

### 6.4 其他（1 笔）

| 提交 | 说明 |
|---|---|
| `857b25250ba` | fix i2c11 |

### 6.5 合并提交（1 笔）

| 提交 | 说明 |
|---|---|
| `ab075565533` | Merge branch 'chaoyi-trng-claude-cherry-MR' into 'prot_810_zephyr'（MR !709） |

## 附录 A：改动文件索引

| 范围 | 文件 | 变更 |
|---|---|---|
| APB TRNG | `drivers/entropy/entropy_ls_apb_trng.c` | `+84 / -126` |
| SoC DTS | `dts/riscv/linkedsemi/lsqsh.dtsi` | `+1 / -1` |
| SoC DTS | `dts/riscv/linkedsemi/prot_soc0.dtsi` | 新增 595 行 |
| OTBN 委派预算 | `soc/linkedsemi/lsqsh/otbn/{Kconfig.default,Kconfig.mbedtls,include/ls_otbn_config.h,otbn_common.c,otbn_delegation.c}` | `+271 / -67` |

## 附录 B：关联提交（不在本区间）

| 主题 | 分支（来源） | 提交 | 说明 |
|---|---|---|---|
| `simple-bus` 拼写引入 | `lsqsh_evb` / `lsqsh_app_evb` 板级提交 | `14ae4bb3c3a` | 引入 `"simpe-bus"` 拼写 |
| `simple-bus` 拼写修正（主分支对应） | linkedsemi / `fix_lslqsh_dtsi_simple_bus` | `11662ce659b` | 与本区间 `0f1d30026eb` 内容相同；提交说明称消除 unit-address 告警，实测结果见 §3.2 |
