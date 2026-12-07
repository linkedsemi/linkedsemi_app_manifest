# Zephyr `prot_810_zephyr` 版本发布说明

## 1. 版本范围

| 项 | 内容 |
|---|---|
| 仓库 / 分支 | `zephyr` / `prot_810_zephyr` |
| 起始基线 | `d32eabe63cb42a512cd84b7d47a47307a557338a`（2026-11-13） |
| 结束提交 | `96953d318b999b0ce17aaf85a9f89f7e30889d7e`（2026-12-02） |
| 覆盖改动 | 作者 `Jc Shi` 的 35 笔非合并提交，归为 8 组 |
| 同期其他提交 | 17 笔（其他作者），见附录 B |
| 关联 LS_SDK | `de227234a62fb09a8dfc4ffaf6f1b6b975baf77d`（P-521 DMEM 容量修正） |

本说明面向使用本分支的驱动、协议栈与应用开发者。改动集中在 OTBN 协处理器、I3C target 模式、mbedTLS 适配、testsuite 计时与 `lsqsh_evb` 板级配置，以及外设时钟、TRNG、I2C 设备树与 LS1028 平台支持。

## 2. 重点特性摘要

- **OTBN ECC 方案层**：新增 P-256 / P-384 / SM2 三条曲线 × ECDSA / SM2 / ECSchnorr 三种方案的 keygen / sign / verify 接口，并开放通用双标量乘 `R = a·P + b·Q`。
- **OTBN 跨核代理加固**：新增总线持有的 staging 缓冲，所有代理族（mbedTLS RSA / ECDSA / ECDSA slot、wolfSSL）统一经对齐槽位收发，消除 cache line 越界维护与静态回复竞态。
- **OTBN 超时统一**：新增 `CONFIG_LS_OTBN_REQUEST_TIMEOUT_MS`，代理调用与本地 session 获取共用一个 120 s 默认值，替换各私有的 1 s / 10 s 超时。
- **I3C target 模式修复**：修复 NACK 后 IBI 完成丢失导致的无限等待与 START/STOP 中断风暴；ISR 迟到时由 RX FIFO 数据补发 `write_requested_cb`。
- **mbedTLS 并发修复**：先安装 Zephyr mutex 后端再初始化堆，避免首次堆锁竞争写空指针。
- **testsuite 计时修正**：长用例改用 64 位 cycle 计数器，修复 600 MHz 下约 7.16 s 回绕。
- **板级默认配置**：`lsqsh_evb` 的 `flash1` 由 32 MB 调整为 4 MB，部分变体默认 C 库由 newlib 切换为 picolibc。
- **外设时钟初始化 hook 化**：外设时钟初始化移入弱 hook，删除 crypto clock helper；TRNG 增加跳过时钟复位的选项。
- **APB TRNG 优化**：按 B 级配置优化 APB TRNG 代码。
- **LS1028 平台支持**：新增 LS1028 SoC 设备树、pinctrl 与 EVB 板。
- **I2C 设备树修正**：i2c 单元地址改为小写。
- **LS1028 SPI 设备树修正**：`qspi2` 节点改用通用名 `spi@40040000`，消除 DTS warning。
- **LS1028 I2C 引脚修正**：I2C11/12/13/14 按 LS1028 引脚改到 PK 口（I2C11 PK04/05、I2C12 PK06/07、I2C13 PK08/09、I2C14 PK10/11）。
- **LS_SDK P-521 DMEM 容量修正**：`ECC_P521_DMEM_TOTAL` 由 4096 调整为 3072，按 OTBN 硬件实际 DMEM 容量收敛（LS_SDK `de227234`）。

## 3. 组件改动明细

### 3.1 OTBN ECC 方案层与通用双标量乘

对应提交：`ee7febee8eb` … `e96984f882f`（12 笔）。

**新增接口**

| 接口 | 说明 |
|---|---|
| `ls_otbn_ecc_scheme_keygen_ex()` | 长度化 keygen，支持 32 B / 48 B 字段宽度 |
| `ls_otbn_ecc_scheme_sign_ex()` | 长度化签名，曲线与方案为两个独立维度 |
| `ls_otbn_ecc_scheme_verify_ex()` | 长度化验签，结果由 `valid` 输出 |
| `ls_otbn_pointops_double_scalar()` | 计算 `R = a·P + b·Q`，走 OTBN mode-3 固件 |

- 曲线：P-256、P-384、SM2；方案：ECDSA、SM2、ECSchnorr，支持 3 × 3 组合。
- 原有 32 字节接口 `ls_otbn_ecc_scheme_keygen/sign/verify` 保留为包装层，行为不变。
- ECSchnorr 按 TPM 2.0 `TPM_ALG_ECSCHNORR` 实现：`r = H(x(kG) ‖ e) mod n`，`H` 由曲线宽度决定（32 B → SHA-256，48 B → SHA-384），其它组合返回 `-ENOTSUP`。
- 方案层内部完成大端/小端转换；点运算层对外为小端，方案层对外为大端。
- 新增软件支撑模块：`otbn_bn_mod`（运行时 limb 数、P-384 蒙哥马利常数）、`otbn_safegcd`（模逆）、`otbn_sha2`（SHA-256/384，供 ECSchnorr 使用），均由 `CONFIG_LINKEDSEMI_OTBN` 编译。
- OTBN 代理服务线程栈统一提升到 3072 B：ECDSA 路径改为在 CPU 侧运行软件方案层，旧 2048 B 栈不足以覆盖。

**安全约束（调用方必须遵守）**

- 签名 nonce `k` 由调用方生成，必须秘密、均匀随机、`[1, n-1]`、一次一用；返回 `-EAGAIN` 时必须换新 `k` 重试。
- SM2 不计算 ZA，调用方必须传入与对端一致的摘要 `e`。
- `ls_otbn_pointops_double_scalar()` 为变时实现，只能用于公开标量（如验签的 `u1/u2`）；秘密标量继续使用常数时间的 `scalar_mult` / `base_mult`。
- 方案层不支持 P-521，返回 `-ENOTSUP`；原有 P-521 软件路径不受影响。

**配套改动（不在本仓库）**

- mbedTLS 侧新增 `mbedtls_ls_otbn_ecdsa_sign_scheme()` / `verify_scheme()`，标准 `mbedtls_ecdsa_*` 按曲线选择原生方案。
- HAL 侧 pointops 固件新增 mode 3，DMEM footprint 同步为 P-256 / P-384 / SM2 = 1472 / 1888 / 1440 字节。

**验证**

- 上板（`lsqsh_evb@1os/lsqsh/cpu1`）3 曲线 × 3 方案 × 3 轮交替，324 条断言全 PASS，三轮 digest 一致。
- 旧 32 字节 API 在 810 回归工程不改源码重新编译并通过。
- 未覆盖：ECDSA × P-384 外部互通（参考数据无此组合）、ECSchnorr `H ≥ n` 越界分支、P-521。

### 3.2 OTBN 跨核代理 staging 缓冲

对应提交：`bb12b45be86` … `72f9675d1c8`（6 笔）。

**新增 API**

```c
struct otbn_deleg_stage *otbn_deleg_stage_acquire(void);
void otbn_deleg_stage_release(void);
void otbn_deleg_stage_wipe(void);
```

- `struct otbn_deleg_stage` 为 4 槽 × 512 B，按 `CONFIG_DCACHE_LINE_SIZE` 对齐。
- `acquire()` 持互斥锁返回同一个总线持有的静态缓冲；`release()` 解锁；`wipe()` 以 volatile 指针整块清零，供密钥材料使用后擦除。
- `OTBN_DELEG_LINE_LEN(len)` 提供按 cache line 向上取整的长度宏。

**行为变化**

- mbedTLS RSA、ECDSA genkey/sign/verify、ECDSA slot，以及 wolfSSL 的 6 个 client 入口全部改为：输入 memcpy 入槽位、发送、收回复、memcpy 回调用方。调用方指针不再跨总线。
- cache 维护只作用于整行对齐的槽位；非整行缓冲不再交给 `csi_dcache_*_range`，消除 `cache_linkedsemi: buffer ... should be aligned to cache line` 告警及 invalidate 连带丢弃邻居脏数据的隐患。
- 一把锁覆盖「打包 → 发送 → 收回复 → 回拷」，同时修复 `recive_params` 单一静态回复缓冲与 `client_sem` 提前释放导致的跨家族并发覆盖。
- slot id 放入 staging 槽位，不再单独按整行 flush。
- RSA 模长超过 `OTBN_DELEG_STAGE_SLOT_BYTES` 时直接拒绝，避免越槽位。

**验证与限制**

- 上板 `otbn_deleg` 28/28 + `otbn_slot` 9/9、mbedTLS 59/59 PASS；两核 cache 对齐告警由各 13 条降为 0。
- wolfSSL 代理族在本板未启用，仅做 `-fsyntax-only` 编译验证，未上板。
- 已知限制：请求超时后对端可能仍在写槽位，当前无序号/代际标记，需在后续版本处理。

### 3.3 OTBN 请求超时统一

对应提交：`c3aa06d3f62` … `dc88a800278`（11 笔）。

**新增 Kconfig**

```text
CONFIG_LS_OTBN_REQUEST_TIMEOUT_MS
  默认 120000 ms，范围 1000 .. 2147483 ms
```

- 单一超时同时覆盖：跨代理总线调用 `otbn_deleg_call()` 的等待，以及本地 `ls_otbn_session_acquire()` 的等待（派生为秒，向下取整）。
- 最小值 1000 ms 保证派生秒数不为 0；最大值保证 `CONFIG * 1000` 不溢出 `K_SECONDS`。
- 新增宏 `LS_OTBN_REQUEST_TIMEOUT_MS`、`LS_OTBN_SESSION_TIMEOUT_S`（`ls_otbn_config.h`），Kconfig 优先，无 Kconfig 的裸库构建回落 120000。
- 新增 `ls_otbn_session_acquire_default()`，供 hash、pointops、RSA keygen 等调用点统一使用。

**迁移影响**

- ECDSA / slot 代理原私有 1 s、RSA / wolfSSL 代理原私有 10 s 全部改为 120 s 默认值。
- 依赖「1 s 内失败」做快速重试或错误恢复的应用，需显式调小该 Kconfig，或接受更长的阻塞时间。
- 长耗时操作（RSA keygen、OTBN 代理）不再被私有短超时误判失败；上板 r90 场景 `elapsed_ms=120020` PASS。
- 删除无调用者的 `mbedtls_ls_otbn_operation_init()` 包装，模块日志注册保留。

### 3.4 I3C target 模式修复

对应提交：`6acb3c4ab57`、`96953d318b9`（2 笔，均改 `drivers/i3c/i3c_linkedsemi.c`）。

**NACK 后 IBI 完成丢失**

- 原实现依赖 target EVENT 中断的锁存状态；事件标志在 `REQ_NOT_SENT` 时被清除，后续 NACK 不再上报，`i3c_ibi_raise()` 在 `SCTRL.EVENT` 保持置位时永久等待，target 反复重试 IBI，形成 START/STOP 中断风暴并拖垮调度器与看门狗。
- 改为从 target EVENT 中断掩码中移除该事件，在 STOP 路径检查 `SSTATUS.EVDET`：ACKED / NACKED 均关闭请求，清 `SCTRL.EVENT` 与 `SSTATUS.EVENT`（同时清 EVDET），释放完成信号量，并跳过应用 `stop_cb`。
- IBI 的 STOP 保留 TX FIFO 预填充，供后续读事务使用；`i3c_ibi_raise()` 的超时判断也改为查询 EVDET。

**ISR 迟到时的写请求上报**

- 原 MATCHED 分支用实时 `STREQWR/STREQRD` 状态位判断写请求；ISR 迟到时 `STREQWR` 已清零，`write_requested_cb` 不会触发（注入 50 µs ISR 延迟可复现 `wr_xfer=0`）。
- 改为在 RXPEND 分支中，当状态既非 WR 也非 IBI 时，由 RX FIFO 已收到的数据合成 `write_requested_cb`；读侧预填充模型不变。

**验证**

- ACK / NACK、HJ / DISEC、停止回调隔离、12.5 MHz 与 6.25 MHz 双核回归 36/36 PASS。
- NACK 场景无持续 `rd_xfers` 风暴，单次启动，心跳持续。

### 3.5 mbedTLS 初始化顺序修复

对应提交：`b7e43e6e01f`。

- `mbedtls_memory_buffer_alloc_init()` 内部会通过 `mbedtls_mutex_init()` 初始化 `heap.mutex`。原实现先初始化堆、后安装 Zephyr ALT 线程后端，导致该次初始化落到空实现，`k_mutex` 等待队列保持全 0；首次堆锁竞争时向空指针写队列。
- 改为在 `init_heap()` 之前调用 `mbedtls_zephyr_threading_init()`，仅在 `MBEDTLS_THREADING_ALT` 下生效。
- 上板并发测试 73/73 PASS；单线程快路径行为不变。

### 3.6 testsuite 64 位 cycle 计时

对应提交：`cfefe7b1000`。

- `tc_start_time` 由 `uint32_t` 改为 `uint64_t`。
- 启用 `CONFIG_TIMER_HAS_64BIT_CYCLE_COUNTER` 时使用 `k_cycle_get_64()` 与 `k_cyc_to_ms_ceil64()`；否则保持原有 32 位路径。
- 修复 600 MHz 下 32 位计数器约 7.16 s 回绕导致长用例（RSA、OTBN 代理）耗时被报成很小值的问题。

### 3.7 `lsqsh_evb` 板级默认配置

对应提交：`529dd1e9086`。

| 项 | 变更 |
|---|---|
| `flash1`（`0x08000000`） | 32 MB → 4 MB（cpu1 / cpu2 / smp 三个 DTS） |
| C 库默认值 | `CONFIG_NEWLIB_LIBC=y` → `CONFIG_PICOLIBC=y` |

- 影响变体：`cpu1_1os`、`cpu1_2os_xip`、`cpu2_2os`、`cpu2_2os_xip`、`smp_smp_xip`。
- 该提交按提交说明仅用于 810 分支形态；linkedsemi 主分支不复用。
- 应用迁移时需确认镜像仍落在 4 MB `flash1` 范围内；切换 picolibc 后需复核二进制体积与格式化输出行为。

### 3.8 其他

- `23f2dc1a4b8`：`.gitignore` 增加 `ls_102x_evb` 目录。

### 3.9 LS_SDK：P-521 pointops DMEM 容量修正

对应 LS_SDK 提交：`de227234a62fb09a8dfc4ffaf6f1b6b975baf77d`（`otbn: clamp P-521 pointops DMEM total to hardware capacity`，`prot_810_sdk` 分支）。

| 项 | 变更 |
|---|---|
| 文件 | `hal_driver/inc/otbn/ls_hal_otbn_p521_pointops.h` |
| 宏 | `ECC_P521_DMEM_TOTAL` |
| 变更 | `4096` → `3072` |

- 将 P-521 pointops 的 DMEM 总量按 OTBN 硬件实际容量收敛，避免申请的 DMEM 超出硬件可用范围。
- 仅影响 P-521 pointops 的 DMEM 占用与布局；上层 ECC 方案层与双标量乘仍不支持 P-521（见第 5 节）。
- 本发布 manifest 中 `LS_SDK` 已固定到 `de227234a62fb09a8dfc4ffaf6f1b6b975baf77d`。

## 4. 验证情况汇总

| 改动 | 验证方式 | 结论 / 备注 |
|---|---|---|
| OTBN ECC 方案层 | 上板 324 条断言、3 轮交替 | 全 PASS；判定 RISK，因外部互通覆盖不足 |
| OTBN staging 缓冲 | 两核 pristine 构建 + 上板 | PASS；wolfSSL 路径未上板 |
| OTBN 超时统一 | 上板 r90 等长耗时场景 + 全量回归 | 120020 ms 场景 PASS |
| I3C target 修复 | 上板 ACK/NACK、HJ/DISEC、双频回归 | 10/10 TC PASS；verdict 未独立判定 |
| mbedTLS 初始化顺序 | 静态反汇编 + 上板并发 73/73 | PASS；测试环境需外部时钟注入 |
| testsuite 64 位计时 | 上板长用例耗时对比 | 修正生效 |
| 板级 4 MB / picolibc | 构建与回归 | 未单独出具上板验证记录 |

## 5. 已知限制与未验证项

- ECDSA × P-384 缺少外部参考向量，仅自洽与 Python 黄金值验证。
- ECSchnorr 的 `H ≥ n` 约减分支未构造出用例。
- 方案层与双标量乘不支持 P-521。
- OTBN staging 的 wolfSSL 代理族未在本板启用，未做上板验证。
- staging 超时后对端仍可能写槽位，缺少序号/代际保护。
- 常量时间实现只保证循环次数固定，最终比较仍有分支；相关威胁模型见任务审查记录。
- I3C 修复的最终 verdict 未由独立 verifier 出具，现有证据为 10 项测试用例全 PASS。

## 6. 提交清单

### 6.1 OTBN ECC 方案层（12 笔）

| 提交 | 说明 |
|---|---|
| `ee7febee8eb` | otbn: add modular arithmetic core |
| `72e6ff36200` | otbn: add scheme layer public header |
| `7725b13a8f8` | otbn: expose double-scalar point operation API |
| `f1e15df7e55` | otbn: add modular arithmetic header |
| `e887dcb0766` | otbn: add ECC signature scheme layer |
| `df81d466cc3` | otbn: add safegcd modular inversion |
| `20ff28b0863` | otbn: add safegcd header |
| `7bb6ed2c340` | otbn: add software SHA-2 helper |
| `3122981c88d` | otbn: add SHA-2 helper header |
| `9b10c9d7ca8` | otbn: implement double-scalar point operation |
| `b750672ba0a` | otbn: size delegation stack for scheme layer |
| `e96984f882f` | otbn: build ECC scheme layer sources |

### 6.2 OTBN staging 缓冲（6 笔）

| 提交 | 说明 |
|---|---|
| `bb12b45be86` | otbn: declare the delegation staging API |
| `17e29663613` | otbn: add a bus-owned staging buffer for delegated payloads |
| `fd611b11aad` | otbn: stage RSA delegation payloads in the bus buffer |
| `3884981fbc7` | otbn: stage ECDSA delegation payloads in the bus buffer |
| `bb84af6b617` | otbn: stage ECDSA slot delegation payloads in the bus buffer |
| `72f9675d1c8` | otbn: stage wolfssl delegation payloads in the bus buffer |

### 6.3 OTBN 超时统一（11 笔）

| 提交 | 说明 |
|---|---|
| `c3aa06d3f62` | otbn: add request timeout Kconfig |
| `b54570a7b16` | otbn: add shared request timeout macros |
| `4231dd9b959` | otbn: add default session acquire helper |
| `731534cfc81` | otbn: use default session timeout in hash |
| `d59d57d53c5` | otbn: use default session timeout in pointops |
| `c53aa2d48ef` | otbn: use default session timeout in keygen |
| `ca789f94b87` | otbn: use request timeout in ecdsa proxy |
| `945212e4005` | otbn: use request timeout in slot proxy |
| `24cdb863d66` | otbn: use request timeout in rsa proxy |
| `a6ae0e2ee09` | otbn: use request timeout in wolfssl proxy |
| `dc88a800278` | otbn: drop unused operation init wrapper |

### 6.4 其他（6 笔）

| 提交 | 说明 |
|---|---|
| `b7e43e6e01f` | mbedtls: init threading backend before heap |
| `6acb3c4ab57` | i3c: fix target ibi completion on nack |
| `96953d318b9` | i3c: report target write request from rx data |
| `cfefe7b1000` | testsuite: use 64-bit cycle counter for test duration |
| `529dd1e9086` | lsqsh_evb board: 4 MB on-chip flash, picolibc |
| `23f2dc1a4b8` | add ls_102x_evb folder to gitignore |

## 附录 A：改动文件索引

| 范围 | 主要文件 |
|---|---|
| OTBN 方案层 | `zephyr/soc/linkedsemi/lsqsh/otbn/{otbn_bn_mod,otbn_safegcd,otbn_sha2,otbn_ecc_scheme}.{c,h}` |
| OTBN 公共头 | `zephyr/soc/linkedsemi/lsqsh/otbn/include/{otbn_ecc_scheme,otbn_pointops,ls_otbn_config}.h` |
| OTBN 代理 | `zephyr/soc/linkedsemi/lsqsh/otbn/otbn_delegation.{c,h}`、`otbn_common.c` |
| mbedTLS / wolfSSL 代理 | `zephyr/soc/linkedsemi/lsqsh/otbn/{mbedtls,wolfssl}/*_mbox.c` |
| I3C | `zephyr/drivers/i3c/i3c_linkedsemi.c` |
| mbedTLS 适配 | `zephyr/modules/mbedtls/zephyr_init.c` |
| testsuite | `zephyr/subsys/testsuite/include/zephyr/tc_util.h` |
| 板级 | `zephyr/boards/linkedsemi/lsqsh_evb/` |

## 附录 B：同期其他作者提交（非本次范围）

| 主题 | 分支（合入 / 来源） | 提交 | 说明 |
|---|---|---|---|
| APB TRNG 优化 | `prot_810_zephyr` / `chaoyi-trng-claude-cherry-MR` | `3e7f982a273` | 按 B 级配置优化 APB TRNG 代码 |
| 外设时钟 hook | `prot_810_zephyr` / `crpt_clock_control` | `16a596dfd1f` … `676bb0f5f66`（8 笔） | 外设时钟初始化移入弱 hook，删除 crypto clock helper；TRNG 增加跳过时钟复位选项 |
| I2C 设备树 | `prot_810_zephyr` / `i2c_fix_warning` | `000d71100a2` | i2c 单元地址改小写 |
| LS1028 支持 | `prot_810_zephyr` / `ls1028_dts_for_prot` | `4c7ad410393`、`bc73adab9b7`、`aa5cc6075fd` | 新增 LS1028 SoC 设备树、pinctrl 与 EVB 板 |
| LS1028 SPI warning | `prot_810_zephyr` / `ls1028_prot_fix` | `6073b25ea36`（对应上游 `dad735d0b8b`） | `qspi2` 节点改用通用 `spi@40040000` 名称，消除 DTS warning |
| LS1028 I2C 引脚 | `prot_810_zephyr` / `fix_1028_i2c_usb_dts` | `792e3ab634a`（对应上游 `5d0c725a8bd`） | I2C11/12/13/14 按 LS1028 引脚改到 PK 口 |
| 合并提交 | `prot_810_zephyr` | `71436712524`、`b430989146b`、`05b6918fb06`、`a30ade30c99` | 分支合并 |

> **注意**：附录 B 不属于本次发布说明的作者范围，列出的目的是保证版本区间完整；其详细验证状态请参考对应任务记录。

**LS1028 设备树补充（2026-12-07）**

最后两笔位于原结束提交 `96953d318b9` 之后，直接提交在 `prot_810_zephyr`，不计入正文 35 笔统计：

- **SPI warning**：`dts/riscv/linkedsemi/lsqsh.dtsi` 中 `qspi2: qspi2@40040000` 改为 `qspi2: spi@40040000`，使用通用 SPI 节点名，消除 DTS warning；`qspi2` 标签、compatible 和寄存器地址不变。
- **I2C 引脚**：`dts/riscv/linkedsemi/ls1028_pinctrl.dtsi` 中 I2C11 由 `PK00/PK01` 改为 `PK04/PK05`；新增 I2C12 `PK06/PK07`；I2C13 保持 `PK08/PK09`；I2C14 由 `PN02/PN05` 改为 `PK10/PK11`。这些是 LS1028 板级引脚；810 应用实际使用 I3C11/I3C13。
