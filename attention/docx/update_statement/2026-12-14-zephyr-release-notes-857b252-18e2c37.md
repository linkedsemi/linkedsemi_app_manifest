# Zephyr `prot_810_zephyr` 版本发布说明

## 1. 版本范围

| 项 | 内容 |
|---|---|
| 仓库 / 分支 | `zephyr` / `prot_810_zephyr` |
| 起始基线 | `857b25250ba44e7ff47c8bcf065d907fc485f1a6`（2026-12-09） |
| 结束提交 | `18e2c371ec75cdae8dd0e6b72af8807aa9c61191`（2026-12-14） |
| 覆盖改动 | 15 笔非合并提交（Jc Shi 5 笔、Eunice 5 笔、liuhangtao 5 笔），归为 3 组；另有 3 笔合并提交 |
| 改动文件 | 12 个，`+721 / -622` |
| 同期其他提交 | 无 |

本区间紧接上一份《2026-12-09-zephyr-release-notes-792e3ab-984a2dc.md》（正文覆盖至 `857b252`）。前半段（`857b252`→`c6469aa`）集中在 eMMC coredump 后端的健壮性加固（含 SDHCI hooks 与 coredump PSRAM 设备树节点），以及 `prot_soc0` 设备树的 pinctrl 拆分与修复；后半段（`c6469aa`→`18e2c371`）合并 `fix_1028_uart_reboot_v2`（`18e2c371ec7`），为 UART 引脚初始化时序与 disable 状态、ns16550 DW APB 中断及 cpu2 boot 保护相关修复。

## 2. 重点特性摘要

- **eMMC coredump 超时与恢复**：bare-metal 轮询统一加 100 ms cycle-counter 超时；写前 CMD13 探测卡状态；数据错误时 CMD12 恢复；修复 retry 循环与本地描述符 ODR 冲突。
- **eMMC coredump 后端加固**：写前检查卡就绪；ENOSPC 只报一次；截断 dump 仍可读，header 记录已落盘前缀的大小与校验和；读取边界收敛；未启用 FATFS multi-partition 时提供弱定义回退。
- **SDHCI coredump hooks 恢复**：重新提供 coredump region 查询、card-ready 检查、busy 标志与 HAL `emmc_protection_init()` 初始化调用。
- **coredump PSRAM 节点**：`lsqsh.dtsi` 新增默认禁用的 `coredump-psram`（8 MiB @ `0x18000000`），板级可按需启用。
- **prot_soc0 DTS 重构**：pinctrl 拆分到 `prot_soc0_pinctrl.dtsi`，移除与被删节点冲突的定义，修复此前“先删除后引用”的解析错误；修正 USB1 DN 引脚命名，新增 UART2（PB06/PB10）绑定。
- **UART 引脚初始化时序**：`uart_linkedsemi` 与 `uart_ns16550` 在 init 阶段先应用 `disable` pinctrl 状态，波特率/格式配置完成后再应用 `default` 状态，避免初始化过程中引脚误输出；两驱动均新增 `BUILD_ASSERT` 要求 UART 实例提供 `default` / `disable` 两个 pinctrl 状态。
- **UART pinctrl disable 状态**：`ls1028_pinctrl.dtsi`（UART1/3/5）与 `prot_soc0_pinctrl.dtsi`（UART1/2/3/5）增加 disable 状态及 `pinctrl-names = "default", "disable"`。
- **NS16550 DW APB 修复与默认配置**：修复 busy-detect 中断在注册回调后未被清除导致 ISR 死循环的问题；LSQSH SoC 默认启用 `CONFIG_UART_NS16550_DW8250_DW_APB=y`。
- **cpu2 boot 保护**：`soc.c` 中 cpu2 boot / flash XIP 辅助函数与 flash extern 仅在 `CONFIG_BOOT_CPU2` 下编译。

## 3. 组件改动明细

### 3.1 SDHCI coredump hooks 恢复

对应提交：`830d8e963df`。

- 在 `CONFIG_DEBUG_COREDUMP_BACKEND_EMMC` 下重新提供：
  - `linkedsemi_sdhci_get_coredump_info(dev, start_block, block_count)`：转调 `emmc_get_coredump_info()`。
  - `linkedsemi_sdhci_card_ready(dev)`：`g_sdhci_busy` 置位时返回 false。
  - `g_sdhci_busy`：`atomic_t`，初始化为 1；`linkedsemi_sdhci_request()` 入口置 1、`out:` 路径置 0，保证至少完成一次请求后才认为卡就绪。
  - `linkedsemi_sdhci_init()` 中通过 `IF_ENABLED(CONFIG_DEBUG_COREDUMP_BACKEND_EMMC, ...)` 调用 `emmc_protection_init()`。
- 新增 include：`zephyr/sys/atomic.h`、`errno.h`。
- 为避免与 SDHCI 头文件的枚举冲突，`emmc_protection_init` / `emmc_get_coredump_info` 使用 `extern` 声明而非包含 HAL 头。

### 3.2 eMMC coredump 常量重命名

对应提交：`9daac5bb661`。

- `emmc_coredump_sdhci.h` 中的局部宏加 `EMMC_CFG_` 前缀，避免与 Kconfig 符号同名遮蔽：`EMMC_CFG_SDHC_BUFFER_ALIGNMENT`、`EMMC_CFG_SD_DATA_RETRIES`、`EMMC_CFG_SD_CMD_TIMEOUT`、`EMMC_CFG_SD_DATA_TIMEOUT`、`EMMC_CFG_SD_CMD_RETRIES`、`EMMC_CFG_SD_RETRY_COUNT`、`EMMC_CFG_MMC_RCA`。
- 声明 `int emmc_check_ready_baremetal(void);`。

### 3.3 eMMC coredump bare-metal 超时与恢复

对应提交：`c215ae7c216`。

- 新增 `BAREMETAL_POLL_TIMEOUT_US = 100000U`（100 ms）与 `baremetal_poll_timeout()`（基于 `k_cycle_get_32()`），并用 `BUILD_ASSERT` 检查换算结果不超过 `UINT32_MAX / 2`。
- 所有 bare-metal 轮询加超时：
  - `linkedsemi_sdhci_wait_command_done()` 超时返回 `-ETIMEDOUT`；
  - `ls_sdhci_reset()` 超时跳出；
  - `linkedsemi_sdhci_transfer_blocking()` 的 CMD/DATA inhibit 预检与收尾等待；
  - 错误路径等待卡空闲及 CMD12 前的 busy 等待。
- 写前探测：`emmc_check_ready_baremetal()` 发送 CMD13（`SD_SEND_STATUS`，RCA 参数），校验 R1 响应且当前状态为 4（transfer）；否则先发 CMD12 再重试一次，仍失败返回 `-EBUSY` / `-EIO`。
- 数据错误恢复：`ls_sdhci_request()` 失败退出时在 `done:` 路径发送 CMD12（`emmc_send_stop()`），避免卡停在 data state。
- 重试条件修正为 `cmd->retries > 0 && (cmd->retries-- > 0)`，避免无符号下溢。
- 本地描述符改名为 `bm_sdhc_command` / `bm_sdhc_data`，避免与 `<zephyr/drivers/sdhc.h>` 的 `struct sdhc_command` / `sdhc_data` 发生 ODR 冲突；常量同步改为 `EMMC_CFG_*`。

### 3.4 eMMC coredump 后端加固

对应提交：`5179bdea5b1`。

- 弱定义回退：`__weak int emmc_get_coredump_info(...)` 返回 `-ENOTSUP`，供未启用 `CONFIG_FS_FATFS_MULTI_PARTITION`（不编译 `emmc_partition.c`）的构建链接；强定义位于 `emmc_partition.c`。
- 写前就绪检查：`coredump_emmc_backend_start()` 调用 `emmc_check_ready_baremetal()`，失败则打印错误并返回，不再写 eMMC。
- 截断 dump 处理：
  - `stored_checksum` / `stored_bytes` 仅累计成功落盘的块；header 写入 `stored_bytes` / `stored_checksum`。
  - `coredump_data_capacity()` = 预留区大小 - 1 个 header 块；`hdr.size` 超过容量时视为无效。
  - 读取路径（`process_stored_dump`、`get_stored_dump_size`、`get_stored_dump`）在 `hdr.error != 0` 时仍暴露已捕获前缀，错误本身通过 `GET_ERROR` 查询。
  - `get_stored_dump()` 拒绝负偏移，并将 `len` 截断到 `hdr.size - off`。
  - `flush_block_buf_if_needed()`：校验和只计算逻辑字节（不含 512 B 填充）；空间耗尽只在首次打印一次；`coredump_emmc_backend_buffer_output()` 出错后停止继续消费。

### 3.5 coredump PSRAM 设备树节点

对应提交：`a86107db770`。

- `dts/riscv/linkedsemi/lsqsh.dtsi` 根节点下新增默认禁用的伪设备节点：

```dts
coredump_psram: coredump-psram {
    compatible = "zephyr,coredump";
    coredump-type = "COREDUMP_TYPE_MEMCPY";
    memory-regions = <0x18000000 DT_SIZE_M(8)>;
    status = "disabled";
};
```

- 板级需要把 8 MiB PSRAM 区域纳入 coredump 时将该节点 `status` 改为 `"okay"`；未启用的板不受影响。

### 3.6 prot_soc0 设备树重组与修复

对应提交：`3e9b2159297`、`9b16d76d676`、`c6469aa5f04`。

- **pinctrl 拆分**（`3e9b2159297`）：`prot_soc0.dtsi` 由 595 行缩减为 52 行，只保留 `lsqsh.dtsi` 引用、新增的 `prot_soc0_pinctrl.dtsi` 引用和 `/delete-node/` 列表；pinctrl 定义/消费者绑定移入新建的 `prot_soc0_pinctrl.dtsi`。
  - 仅保留实际外设：UART1/3/5、I2C1~I2C7、I2C11~I2C14、SPI1~SPI4（SPI3/4 四线）、USB1（PC00/PC01）、MJTAG1、QSPI2。
  - 删除原先与被删节点冲突的 CAP/PWM/UART4/6/7/8/11/I2C8/9/10/MJTAG3 pinctrl 与消费者，消除“先删除后引用”的解析错误。
- **USB1 引脚命名**（`9b16d76d676`）：`usb1_dm_pc01` → `usb1_dn_pc01`，同步更新 `&usb1` 的 `pinctrl-0`（GPIO 模式节点 `usb1_dm_gpio_pc01` 保留）。
- **UART2 绑定**（`c6469aa5f04`）：新增 `uart2_tx_pb06` / `uart2_rx_pb10`（`UART2_TXD_FUNC4_PB06_PINMUX` / `UART2_RXD_FUNC4_PB10_PINMUX`）与 `&uart2` 消费者节点。

### 3.7 UART 引脚 disable 状态与初始化时序

对应提交：`912238f2259`、`e6e849faf7f`、`28dd8cfaed0`、`2dc5be47631`；合并于 `18e2c371ec7`（`fix_1028_uart_reboot_v2`）。

- **linkedsemi UART 驱动**（`912238f2259`）：新增 `PINCTRL_STATE_DISABLE`（`PINCTRL_STATE_PRIV_START`）；`uart_ls_init()` 入口先应用 disable 状态，把 `PINCTRL_STATE_DEFAULT` 的调用从时钟/复位配置之后移到波特率与格式配置完成之后，保证控制器就绪前引脚保持断开；新增 `BUILD_ASSERT` 要求启用 `CONFIG_PINCTRL` 时每个 UART 实例必须有 `default` / `disable` 两个 pinctrl 状态。
- **ns16550 驱动**（`e6e849faf7f`）：`uart_ns16550_init()` 应用 disable 状态，`uart_ns16550_configure()` 末尾再应用 default 状态；同样新增 `BUILD_ASSERT` 校验两个 pinctrl 状态。
- **ls1028 设备树**（`28dd8cfaed0`）：为 UART1/3/5 增加 `pn03_disabled` / `pn04_disabled` / `pn13_disabled` / `pn14_disabled` 节点，`pinctrl-1` 指向 disable 状态，`pinctrl-names` 改为 `"default", "disable"`。USB1 alternate pin 状态在该分支已存在，未改动。
- **prot_soc0 设备树**（`2dc5be47631`）：为 UART1/2/3/5 增加 `pn03_disabled` / `pn04_disabled` / `pn13_disabled` / `pn14_disabled` / `pb06_disabled` / `pb10_disabled` 节点，`pinctrl-1` 指向 disable 状态，`pinctrl-names` 改为 `"default", "disable"`。
- **影响**：启用 `CONFIG_PINCTRL` 时 UART 节点必须同时提供 `default` 与 `disable` 两个状态，否则构建阶段 `BUILD_ASSERT` 失败；关闭 `CONFIG_PINCTRL` 时不受影响。

### 3.8 NS16550 与 SoC 修复

对应提交：`146c662a3b9`、`0c727589ace`、`ba1d8c3d369`。

- **DW APB busy-detect 中断**（`146c662a3b9`）：DesignWare 8250 的 busy-detect 中断没有 IER 位，只能通过读 USR 清除。原实现只在未注册回调的分支清除，注册回调后中断持续置位导致 ISR 死循环；现在无论是否注册回调都清除，并使用回调缓存的 IIR 读取状态，避免吞掉 pending 的 THRE 事件。
- **DW APB 默认启用**（`0c727589ace`）：`soc/linkedsemi/lsqsh/Kconfig.defconfig` 中 `CONFIG_UART_NS16550_DW8250_DW_APB` 默认 `y`，LSQSH 默认启用 DesignWare APB 8250 兼容路径。
- **cpu2 boot 保护**（`ba1d8c3d369`）：`soc.c` 中 `boot_cpu2()` 等 cpu2 boot / flash XIP 切换辅助函数及 flash extern 仅在 `CONFIG_BOOT_CPU2` 下编译；修正文件末尾缺失换行。

## 4. 验证情况汇总

| 改动 | 验证方式 | 结论 / 备注 |
|---|---|---|
| SDHCI / eMMC coredump 后端 | 代码静态审阅；区间内未附构建/上板记录 | 未验证 |
| coredump PSRAM 节点 | 随 `lsqsh_evb_cpu1.dts` 预处理 + dtc 1.6.1（Zephyr `dts.cmake` 参数） | 无 error；告警仍为 24 条 `simple_bus_reg` + 4 条 `unique_unit_address_if_enabled`，与区间前一致 |
| `prot_soc0.dtsi` + `prot_soc0_pinctrl.dtsi` | 预处理 + dtlib 解析（`c6469aa5`） | 解析 PASS（区间前在 `&uart4` 处报 `undefined node label`） |
| UART 引脚/ns16550 改动（`c6469aa5`→`18e2c371`） | 代码审阅；未附构建/上板记录 | 未验证 |

本区间未提供构建日志或上板验证记录；上述结论来自代码审阅与 DTS 静态核对。

## 5. 已知限制与未验证项

- eMMC coredump 改动未做构建/上板验证（包括异常注入、截断、ENOSPC、CMD13/CMD12 恢复路径）。
- `emmc_check_ready_baremetal()` 依赖 `DT_ALIAS(sdhc0)`；仅在启用 `CONFIG_DEBUG_COREDUMP_BACKEND_EMMC` 时编译。
- `emmc_get_coredump_info()` 的弱回退仅在未编译 `emmc_partition.c`（`CONFIG_FS_FATFS_MULTI_PARTITION` 关闭）时生效，返回 `-ENOTSUP`，此时 coredump 区域不可用。
- `g_sdhci_busy` 初值为 1，第一次 `linkedsemi_sdhci_request()` 完成前 `linkedsemi_sdhci_card_ready()` 返回 false。
- `coredump_psram` 节点默认 `disabled`，未启用时不参与 coredump。
- 启用 `CONFIG_PINCTRL` 时，UART 节点必须同时提供 `default` 和 `disable` 两个 pinctrl 状态（`uart_linkedsemi` / `uart_ns16550` 均以 `BUILD_ASSERT` 强制检查），缺少 `disable` 状态会导致构建失败。
- `CONFIG_BOOT_CPU2` 未启用时，`soc.c` 中的 cpu2 boot / flash XIP 辅助函数及 flash extern 不参与编译，依赖这些符号的代码需同步加条件保护。
- `CONFIG_UART_NS16550_DW8250_DW_APB` 在 LSQSH 上默认开启，未显式关闭的工程会切换到 DW APB 驱动路径。

## 6. 提交清单

### 6.1 eMMC coredump（5 笔）

| 提交 | 说明 |
|---|---|
| `830d8e963df` | drivers: sdhc: restore eMMC coredump hooks |
| `9daac5bb661` | soc: linkedsemi: rename eMMC coredump constants |
| `c215ae7c216` | soc: linkedsemi: add eMMC coredump poll timeouts |
| `5179bdea5b1` | soc: linkedsemi: harden eMMC coredump backend |
| `a86107db770` | dts: linkedsemi: describe eMMC coredump PSRAM region |

### 6.2 prot_soc0 设备树（3 笔）

| 提交 | 说明 |
|---|---|
| `3e9b2159297` | prot_soc0 fix |
| `9b16d76d676` | prot_soc_fix1 |
| `c6469aa5f04` | uart2_fix |

### 6.3 合并提交（3 笔）

| 提交 | 说明 |
|---|---|
| `dee681f7cff` | Merge branch 'prot_810_zephyr' of http://10.10.20.8:8000/sw/zephyr into prot_810_zephyr（Jc Shi） |
| `10bdacf0843` | Merge branch 'prot_810_zephyr' of http://10.10.20.8:8000/sw/zephyr into prot_810_zephyr（Eunice） |
| `18e2c371ec7` | Merge branch 'fix_1028_uart_reboot_v2' into 'prot_810_zephyr'（Eunice） |

### 6.4 UART 引脚与 ns16550 修复（7 笔）

| 提交 | 说明 |
|---|---|
| `912238f2259` | fix(uart): linkedsemi: disable the pins before init and apply the default state last |
| `e6e849faf7f` | fix(uart): ns16550: disable the pins during init and connect them when configuring |
| `146c662a3b9` | fix(ns16550): clear DW APB busy detect irq when cb is set |
| `0c727589ace` | feat(soc): linkedsemi lsqsh: default UART_NS16550_DW8250_DW_APB to y |
| `ba1d8c3d369` | fix(soc): linkedsemi lsqsh: guard cpu2 boot helpers with CONFIG_BOOT_CPU2 |
| `28dd8cfaed0` | dts: linkedsemi: add ls1028 uart disable pinctrl |
| `2dc5be47631` | dts: linkedsemi: add prot_soc0 uart disable pinctrl states |

## 附录 A：改动文件索引

| 范围 | 文件 | 变更 |
|---|---|---|
| SDHCI hooks | `drivers/sdhc/sdhci-of-linkedsemi.c` | `+67 / -0` |
| eMMC coredump | `soc/linkedsemi/lsqsh/coredump/emmc_coredump_sdhci.h` | `+11 / -9` |
| eMMC coredump | `soc/linkedsemi/lsqsh/coredump/emmc_baremetal.c` | `+160 / -31` |
| eMMC coredump | `soc/linkedsemi/lsqsh/coredump/coredump_backend_emmc.c` | `+85 / -19` |
| SoC DTS | `dts/riscv/linkedsemi/lsqsh.dtsi` | `+10 / -0` |
| SoC DTS | `dts/riscv/linkedsemi/prot_soc0.dtsi` | `+1 / -544` |
| SoC DTS | `dts/riscv/linkedsemi/prot_soc0_pinctrl.dtsi` | 新增 301 行（含 UART disable 状态） |
| UART 驱动 | `drivers/serial/uart_linkedsemi.c` | `+23 / -7` |
| UART 驱动 | `drivers/serial/uart_ns16550.c` | `+38 / -9` |
| SoC DTS | `dts/riscv/linkedsemi/ls1028_pinctrl.dtsi` | `+20 / -3` |
| SoC 配置 | `soc/linkedsemi/lsqsh/Kconfig.defconfig` | `+3 / -0` |
| SoC | `soc/linkedsemi/lsqsh/soc.c` | `+2 / -0` |

## 附录 B：关联提交（不在本区间）

| 主题 | 分支（来源） | 提交 | 说明 |
|---|---|---|---|
| 上一份发布说明的结束提交 | prot_810_zephyr | `857b25250ba` | fix i2c11；本区间起点 |
| 上一份发布说明 | — | `files/change/2026-12-09-zephyr-release-notes-792e3ab-984a2dc.md` | 覆盖 `792e3ab` ~ `857b252` |
