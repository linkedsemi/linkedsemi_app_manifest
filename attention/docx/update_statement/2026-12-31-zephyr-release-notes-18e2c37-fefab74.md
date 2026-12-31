# Zephyr `prot_810_zephyr` 版本发布说明

## 1. 版本范围

| 项 | 内容 |
|---|---|
| 仓库 / 分支 | `zephyr` / `prot_810_zephyr` |
| 起始基线 | `18e2c371ec75cdae8dd0e6b72af8807aa9c61191`（2026-12-14） |
| 结束提交 | `fefab74ca3e42cc3871ae3936c107d1ac77a0131`（2026-12-30） |
| 覆盖改动 | 56 笔非合并提交（Jc Shi 54 笔、Eunice 2 笔），zephyr 侧归为 4 组；区间内无合并提交；另有 3 个关联仓库自 2026-12-14 起的更新 |
| 改动文件 | 14 个，`+1032 / -275` |
| 同期其他提交 | 无（56 笔均已归组） |
| 关联 LS_SDK | `de227234a62fb09a8dfc4ffaf6f1b6b975baf77d`（`prot_810_sdk`，2026-12-07；2026-12-14 之后无新提交） |
| 关联 mbedtls | `f461765a7f1b28295222dda00fc06685d9830d83`（`prot_810_mbedtls`，2026-12-25；`sha512 update`） |
| 关联 pfr_tpm | `2fa8ba82abd0af87895b6ecf314711f34eb11aac`（`prot_810_pfr_tpm`，2026-12-15；SPI filter 与 sample 修改） |

本区间紧接上一份《2026-12-14-zephyr-release-notes-857b252-18e2c37.md》（正文覆盖至 `18e2c371`）。zephyr 侧前半段（12-17）将 OTBN 超时拆分为本地 session 获取与跨核回复等待两个独立的毫秒级配置；中后段（12-23 ~ 12-30）以 OTBN 线程锁取代委托会话预算，把加锁责任下放到各服务端 handler，并为 ECDSA / slot 服务端增加可注册的软件回调，期间一度引入的独立 slot 软适配器、per-op 回调表与“取锁超时再回退”语义已在 12-30 收敛删除。另含 `lsqsh_evb` 板级 UART disable pinctrl、mctp 链接段调整，以及 mbedtls、pfr_tpm 自 2026-12-14 之后的同步更新（LS_SDK 无更新）。

## 2. 重点特性摘要

- **OTBN 超时拆分与毫秒化**：移除单一 `CONFIG_LS_OTBN_REQUEST_TIMEOUT_MS`，拆为 `CONFIG_LS_OTBN_SESSION_REQUEST_TIMEOUT_MS`（本地会话获取，默认 120 s，0 为非阻塞）与 `CONFIG_LS_OTBN_DELEG_REPLY_TIMEOUT_MS`（跨核回复等待，默认 120 s）；`ls_otbn_session_acquire()` 超时参数由秒改为毫秒。
- **OTBN 线程锁**：新增 `ls_otbn_thread_lock()` / `ls_otbn_thread_unlock()`，在递归 `otbn_lock` 上额外持有一层以覆盖多步操作；取代原委托服务端的一次性会话预算。
- **委托分发改为纯传输**：`otbn_deleg_server_dispatch()` 只做 op 查表与 handler 调用；ECDSA/slot 硬件路径、RSA modexp、wolfSSL 6 个 handler 各自在入口取线程锁（默认 2000 ms），取锁超时返回 `LS_OTBN_ERR_TIMEOUT`。
- **ECDSA 服务端软件回调**：服务端可注册 genkey / sign / verify 回调，注册后直接接管对应操作，不运行 mbedtls、不取 OTBN 线程锁；普通与 caller-RNG 变体共用同一回调。
- **ECDSA slot 签名回调**：服务端可注册一个跨槽位共享的 sign 回调，handler 解析槽位私钥后以 MPI 形式传入；新增 `ls_otbn_ecdsa_key_slot_get()` 查询槽位描述。
- **服务端输入校验加固**：ECDSA/slot handler 增加空指针检查（`LS_OTBN_ERR_PROTO`）与哈希长度上限检查（`LS_OTBN_ERR_MSGSIZE`）；后端/回调返回的正值错误统一归一为 `LS_OTBN_ERR_PROTO`。
- **代理客户端内存修复**：ECDSA verify 导出 MPI 失败时改走统一 `exit`，确保 staging 槽位被擦除并释放，不再泄漏。
- **可配置委托服务线程栈**：新增 `CONFIG_LS_OTBN_DELEG_SERVER_STACK_SIZE`（默认 3072 B，范围 1024..65536），替换硬编码的 3072。
- **`lsqsh_evb` UART disable pinctrl**：为 uart1/3/4/6/7 补齐 `default` / `disable` 两个 pinctrl 状态及对应引脚 disable 节点。
- **mctp 链接脚本修正**：`mctp_usb.ld` 由 `SECTIONS` 改为 `ROM_SECTIONS`，消除 flash 中的空白段。
- **mbedTLS SHA 接口**（mbedtls `92c3c571670`）：mbedtls sha 接口与软件保持一致。
- **pfr_tpm SPI filter 解耦**（pfr_tpm `7875fd5893a`）：未使用的 `spif2`、`spif3` 直接 disable 时，原 `spif_switch_to_master_handle()` 会因配对检查设备未绑定触发断言，导致在用 spif 设备切换失败；驱动改为仅设备不在配对表时断言，配对命中但 check 设备未绑定则跳过冲突检查，解除未使用与在用 spif 设备的耦合。

## 3. 组件改动明细

### 3.1 OTBN 超时拆分与毫秒化

对应提交：`318b2f7e2b5` … `961636a4ea9`（7 笔）。

**Kconfig 调整**

| 符号 | 变更 |
|---|---|
| `CONFIG_LS_OTBN_REQUEST_TIMEOUT_MS` | 删除（原默认 120000，范围 1000..2147483） |
| `CONFIG_LS_OTBN_SESSION_REQUEST_TIMEOUT_MS` | 新增；默认 120000，范围 0..3600000；本地 session 获取；0 表示不等待（非阻塞） |
| `CONFIG_LS_OTBN_DELEG_REPLY_TIMEOUT_MS` | 新增；仅客户端（`depends on LS_OTBN_DELEGATION_CLIENT`）；默认 120000，范围 1..3600000；`otbn_deleg_call()` 外层回复等待 |
| `CONFIG_LS_OTBN_DELEG_SESSION_TIMEOUT_MS` | 默认 2000 不变；范围 100..60000 → 0..3600000；语义改为服务端线程锁超时（0 表示立即尝试） |
| `CONFIG_LS_OTBN_OPERATION_TIMEOUT_MS` | 默认 15000 不变；新增范围 1..3600000（取消人工 180 s 上限） |
| `CONFIG_LS_OTBN_KEYGEN_OPERATION_TIMEOUT_MS` | 默认 180000 不变；新增范围 1..3600000 |

**API 与宏**

- `ls_otbn_session_acquire()` 第二参数由 `otbn_timeout_s`（秒）改为 `otbn_timeout_ms`（毫秒）；内部改用 `k_mutex_lock(..., K_MSEC(timeout_ms))`，不再做秒向下取整；`0` 表示不等待。日志字段由 `timeout` 改为 `timeout_ms`。
- 删除 `LS_OTBN_SESSION_TIMEOUT_S`；新增宏 `LS_OTBN_SESSION_REQUEST_TIMEOUT_MS`、`LS_OTBN_DELEG_REPLY_TIMEOUT_MS`（位于 `ls_otbn_config.h`，Kconfig 优先；无 Kconfig 的裸库构建均回落 120000）。
- `ls_otbn_session_acquire_default()` 改用 `LS_OTBN_SESSION_REQUEST_TIMEOUT_MS`。
- 四个代理族的客户端回复超时统一指向 `LS_OTBN_DELEG_REPLY_TIMEOUT_MS`：`OTBN_DELEG_TIMEOUT_ECDSA_MS`（ECDSA 与 slot）、`OTBN_DELEG_TIMEOUT_RSA_MS`、wolfSSL 的 ECDSA/RSA 宏。

**迁移影响**

- 直接调用 `ls_otbn_session_acquire()` 且按秒传参的代码需改为毫秒；传 0 现在表示非阻塞，而不是 0 秒阻塞。
- ECDSA/slot/RSA/wolfSSL 客户端默认回复等待仍为 120 s，但已与本地 session 获取解耦，可分别调整。
- 服务端线程锁超时默认仍为 2000 ms，上限扩展至 3600 s，并允许 0 做非阻塞探测。

### 3.2 OTBN 线程锁与委托服务端职责

对应提交：`70adbcbe162` … `343dc1fb6c7`（9 笔）。

**新增 API**

```c
int ls_otbn_thread_lock(otbn_timeout_ms timeout_ms);
int ls_otbn_thread_unlock(void);
```

- `ls_otbn_thread_lock()` 在递归 `otbn_lock` 上额外持有一层，供多步操作跨子操作独占 OTBN；期间本线程内部的 `ls_otbn_session_acquire/release` 正常嵌套（lock_count 1 → 2 → 1），其他线程仍按自己的超时在锁上等待。
- 当前线程已持有线程锁或已持有 session 时返回 `-EBUSY`；等待超时返回 `-EBUSY`；委托客户端镜像返回 `-EPERM`；`0` 表示不等待。
- `ls_otbn_thread_unlock()` 校验持有者；若 handler 泄漏了内层 session，先清理 `otbn_owner_thread` / `current_otbn_firmware` 并释放那一层锁，再释放线程锁；释放前先清除 owner，避免 `k_mutex_unlock()` 唤醒高优先级等待者时状态不一致。非持有者调用返回 `-EBUSY`。
- 本地 OTBN 调用方同样可以使用该接口（`9748651c658`）。

**移除会话预算**

- 删除 `ls_otbn_deleg_budget_begin/end/expired/wait_ms`、`ls_otbn_deleg_budget` 结构及 `ls_otbn_deleg_budget_expired()` 判断，委托分发不再把预算过期改写为 `LS_OTBN_ERR_TIMEOUT`。
- `ls_otbn_session_acquire()` 不再读取请求级预算，只按调用方传入的 `timeout_ms` 等待。

**委托分发与 handler 加锁**

- `otbn_delegation.c`：新增并导出 `otbn_deleg_server_dispatch(req, reply)`；先清零 reply，对 NULL 参数返回 `LS_OTBN_ERR_PROTO`，查找 op 后仅调用 handler；`server_handle()` 通过它取得 `err` 后回包。未知 op 仍返回 `OTBN_DELEG_ERR_UNKNOWN_OP`。该入口供服务端测试直接调用。
- 各服务端 handler 自行取锁，默认使用 `LS_OTBN_DELEG_SESSION_TIMEOUT_MS`；取锁失败返回 `LS_OTBN_ERR_TIMEOUT`，成功与错误路径均配对解锁：
  - ECDSA genkey / sign / verify（含 `_rng` 变体）：未注册回调时取锁走本地硬件路径；注册回调时直接调用回调、不取锁。
  - ECDSA slot（含 `_rng` 变体）：同上。
  - RSA modexp：`rsa_modexp_server()` 包装 `rsa_modexp_server_impl()`，入口取线程锁。
  - wolfSSL：新增 `wolfssl_deleg_handler_run()` 统一包装 genkey / sign / verify / shared_secret / RSA modexp pub / prv 六个 handler；`wolfssl_curve_supported()` 增加 `__maybe_unused`。
- `otbn_delegation.c` 服务线程栈由硬编码 3072 改为 `CONFIG_LS_OTBN_DELEG_SERVER_STACK_SIZE`（默认 3072，范围 1024..65536，`depends on LS_OTBN_DELEGATION_SERVER`）；Kconfig 说明该线程还需容纳应用回调栈。

### 3.3 ECDSA / slot 服务端软件回调

对应提交：`547e5ca6dde` … `fefab74ca3e`（36 笔，含中间方案引入与收敛）。

**ECDSA 回调接口（仅服务端）**

| 接口 | 说明 |
|---|---|
| `ls_mbedtls_ecdsa_genkey_cb` | 与 `mbedtls_ecdsa_genkey()` 同签名 |
| `ls_otbn_deleg_server_ecdsa_genkey_cb_register()` / `_unregister()` | 注册/清除 keygen 回调，同时覆盖普通与 caller-seed 变体 |
| `ls_mbedtls_ecdsa_sign_cb` | 与 `mbedtls_ecdsa_sign()` 同签名 |
| `ls_otbn_deleg_server_ecdsa_sign_cb_register()` / `_unregister()` | 注册/清除 sign 回调，同时覆盖普通与 caller-nonce 变体 |
| `ls_mbedtls_ecdsa_verify_cb` | 与 `mbedtls_ecdsa_verify()` 同签名 |
| `ls_otbn_deleg_server_ecdsa_verify_cb_register()` / `_unregister()` | 注册/清除 verify 回调 |

- 每类操作一个回调，保存在 ECDSA family 静态变量中，不进入委托 op 表；回调指针无锁读取，须在委托请求开始前或无请求在途时注册/清除；注销不等待正在执行的回调。
- 注册后 handler 直接调用回调：不运行 `mbedtls_ecdsa_*()`、不取 OTBN 线程锁、不进入硬件路径；回调自行决定使用软件实现还是调用 OTBN/mbedtls（若调用本地 OTBN，需自行遵守加锁与会话规则）。
- 回调运行在委托服务线程，受 `CONFIG_LS_OTBN_DELEG_SERVER_STACK_SIZE` 约束，且必须在客户端回复超时内返回；不得保留输入/输出指针；genkey 回调需按 `mbedtls_ecdsa_genkey()` 约定填充 `ctx`。
- 返回值：0 成功；`LS_OTBN_ERR_*` 原样透传；其他负值以 `LS_OTBN_ERR_MBEDTLS` 上报并将原值写入 `reply->arg[0]`；正值归一为 `LS_OTBN_ERR_PROTO`。
- `mbedtls_otbn_ecdsa_mbox.h` 按角色裁剪：客户端入口声明归入 `CONFIG_LS_OTBN_DELEGATION_CLIENT` 段，服务端回调接口归入 `CONFIG_LS_OTBN_DELEGATION_SERVER` 段；slot 头文件保持同样的角色分段并引入 `ls_otbn_config.h`。

**slot 回调接口（仅服务端）**

| 接口 | 说明 |
|---|---|
| `ls_mbedtls_ecdsa_slot_sign_cb` | 槽位签名回调类型，与 `mbedtls_ecdsa_sign()` 同签名 |
| `ls_otbn_deleg_server_ecdsa_key_slot_sign_cb_register()` / `_unregister()` | 注册/清除跨槽位共享的 sign 回调 |
| `ls_otbn_ecdsa_key_slot_get(slot_id, &gid, &d, &klen)` | 查询槽位注册的曲线、借用密钥缓冲指针与长度；出参均可为 NULL |

- 一个 sign 回调服务所有槽位；handler 从槽位表取出私钥装入 MPI `key` 后传入回调的 `d` 参数。普通 slot op 传入 handler 熵 RNG，client-nonce op 传入 one-shot RNG。
- 回调独立于槽位表：可在 `ls_otbn_ecdsa_key_slot_register()` 之前或之后注册，注销槽位不会清除回调；无回调时按线程锁走本地硬件路径。
- `ls_otbn_ecdsa_key_slot_get()` 越界返回 `LS_OTBN_ERR_RANGE`，未注册返回 `LS_OTBN_ERR_NOENT`；返回的密钥缓冲仍归注册方所有，需保持有效直至注销槽位。

**输入与错误处理加固**

- 空指针检查：genkey 检查 `data[0..1]`，sign / verify（含 `_rng` 变体）检查 `data[0..3]`，不满足返回 `LS_OTBN_ERR_PROTO`。
- 哈希长度检查：`arg[1] > curve_size` 返回 `LS_OTBN_ERR_MSGSIZE`（sign / sign_rng / verify）。
- 后端或回调返回正值错误时统一归一为 `LS_OTBN_ERR_PROTO`。
- 客户端 ECDSA verify：`mbedtls_mpi_write_binary_le()` 失败不再直接返回，而是经 `exit:` 统一执行 `otbn_deleg_stage_wipe()` 与 `otbn_deleg_stage_release()`；移除局部 `ECDSA_MPI_WRITE` 宏。

**设计收敛说明**

- 12-23 ~ 12-28 曾引入独立 `otbn_deleg_slot_soft.c` slot 软适配器、弱 hook `ls_otbn_ecdsa_slot_soft_sign`、委托 op 表内的 per-op 回调/超时字段，以及“先按注册超时取锁、取锁失败再回调”的语义（`547e5ca6dde` … `c4dd978eb79`）。
- 12-30 最终收敛（`eec1a9a1b69` … `fefab74ca3e`）：回调接口改为 `ls_otbn_deleg_server_*` 命名并下沉到各 family 静态存储，删除委托回调注册表与 per-op 字段、简化 op 表；注册回调即直接接管后端，不再尝试取锁；独立 slot 软适配器及其 CMake 条目删除。
- 最终树中不存在 `otbn_deleg_slot_soft.c`，`otbn/CMakeLists.txt` 无净改动；`otbn_delegation.h` 的净改动仅含 include 调整、`otbn_deleg_server_dispatch()` 声明与注释更新。

### 3.4 其他

对应提交：`2eded61207c`、`64f42da0e59`、`8385622f0f2`、`1d516af41de`（4 笔）。

- **`lsqsh_evb` UART disable pinctrl**（`64f42da0e59`）：`boards/linkedsemi/lsqsh_evb/lsqsh_evb_pinctrl.dtsi` 新增 `/omit-if-no-ref/` disable 节点 `pn03_disabled` / `pn04_disabled` / `pa12_disabled` / `pa13_disabled` / `pf13_disabled` / `pf14_disabled` / `pg06_disabled` / `pg08_disabled`；`uart1`、`uart3`、`uart4`、`uart6`、`uart7` 增加 `pinctrl-1` 指向对应 disable 节点，`pinctrl-names = "default", "disable"`。补齐上一版驱动 `BUILD_ASSERT` 强制要求的双 pinctrl 状态（见 12-14 发布说明 3.7）。
- **mctp 链接段**（`8385622f0f2`）：`subsys/pmci/mctp/CMakeLists.txt` 将 `mctp_usb.ld` 的投放位置由 `SECTIONS` 改为 `ROM_SECTIONS`。该脚本通过 `ITERABLE_SECTION_ROM(mctp_usb_class_inst, ...)` 声明 ROM 段，改为放入 `ROMABLE_REGION` 后消除镜像尾部（flash）空洞。
- **cpu2 boot 编译保护回退**（`2eded61207c` + `1d516af41de`）：前者去掉 `soc.c` 中 cpu2 boot 辅助函数与 flash 相关的 `CONFIG_BOOT_CPU2` 保护并收窄 `flash_ear_offset_set()` 条件，后者原样恢复；两笔合计对 `soc.c` 无净改动，最终保持 `CONFIG_BOOT_CPU2` 保护不变。

### 3.5 mbedTLS：SHA-512 接口与软件保持一致（2026-12-14 之后）

对应提交（`prot_810_mbedtls`）：`92c3c571670`（`sha512 update`，2026-12-25），经 `f461765a7f1` 合入。相对 2026-12-14 时点（manifest 固定 `5d71b746fb7`）仅此一笔功能改动：1 个文件，`+32 / -26`。

本次修改使硬件 SHA-512/384 的调用契约与 mbedtls 软件实现保持一致：`init` 只初始化上下文；`starts` 负责开始/重启计算并重置引擎状态；多个上下文可并存（共享引擎与缓冲在锁上串行）；`free` 可在未 `finish` 时释放上下文并解锁；`update`/`finish` 按 mbedtls 标准流程调用。

- `library/sha512_alt.c`：
  - 同步原语改为 Zephyr 静态定义：删除 `mbedtls_threading_mutex_t doneLock` 与 `<mbedtls/threading.h>`，改用 `K_MUTEX_DEFINE(sha512_done_lock)` 并引入 `<zephyr/kernel.h>`；`struct k_sem sha384_sha512_sem;` 改为 `K_SEM_DEFINE(sha384_sha512_sem, 0, 1)`。
  - `mbedtls_sha512_init()` 仅做 `memset(ctx, 0, ...)`、幂等 `IRQ_CONNECT()` 与 `irq_enable()`；不再每次重新初始化互斥锁/信号量，也不再重置共享引擎状态（`buffer_idx`、`total_cnt`、`INTR_MSK/CLR`）。
  - `mbedtls_sha512_starts()` 首次进入时获取 `sha512_done_lock`（`K_FOREVER`），记录 `ls_sha_ctx = ctx` 并置 `ctx->start_calc_symbol = true`；持锁期间 `k_sem_reset(sha384_sha512_sem)` 并复位共享状态。锁覆盖 `starts → update → finish` 整段，使共享同一引擎/缓冲的多上下文串行执行，避免穿插破坏计算；已持锁的 re-start 跳过重复加锁。
  - `mbedtls_sha512_free()`：若上下文尚未 finish 且仍持有引擎（`ctx->start_calc_symbol && ls_sha_ctx == ctx`），先复位共享状态、清 `ls_sha_ctx` 并解锁，再清零上下文，避免错误路径放弃时后续操作死锁。
  - `update` / `finish` 移除原先在函数内按需加锁的逻辑，统一 `assert(ls_sha_ctx == ctx)`；`finish` 结束时 `k_mutex_unlock(sha512_done_lock)`。
- 影响：多上下文并发 SHA-384/512 会串行等待锁；调用方若 `starts` 后既不 `finish` 也不 `free`，其他上下文将一直等待。静态初始化消除 `init` 并发重初始化的竞态；`starts` 会清除上次超时可能残留的完成信号量。

### 3.6 pfr_tpm：SPI filter 切换与 sample 修改（2026-12-14 之后）

对应提交（`prot_810_pfr_tpm`，2026-12-15，共 2 笔）：`7875fd5893a`、`2fa8ba82abd`。相对 `be17c49227a`（master，2026-11-06）共 3 个文件，`+136 / -8`。

**SPI filter 切换修正**

对应提交：`7875fd5893a`（`drivers/pfr/spi/spi_filter.c`，`+5 / -3`）。

- 背景：当前未使用 `spif2`、`spif3`，直接 disable 后发现未使用设备与 `spif_switch_to_master_handle()` 的判断耦合——配对检查设备未绑定时 `device_get_binding()` 返回 NULL 触发 `__ASSERT_NO_MSG(0)`，导致在用 spif 设备调用该接口失败。
- 修改：新增 `pair_found` 标记，仅当设备名不在配对表时断言；配对表命中但对应 check 设备未绑定（已 disable）时跳过 master 冲突检查，直接应用 `PINCTRL_STATE_MASTER`，未使用的 spif 设备不再影响在用设备。

**sample 修改**

对应提交：`2fa8ba82abd`（`4.5 fix spi sample`）。

- `samples/spif_master_monitor_filter_passthrough_no_passthrough/src/main.c`（`+15 / -5`）：
  - 引入 `<zephyr/version.h>` 与 `SPIF_MANUAL_CS_INIT(dev)` 宏：`ZEPHYR_VERSION_CODE >= ZEPHYR_VERSION(4, 5, 0)` 时在 `spi_config.cs` 中显式设置 `.cs_is_gpio = true`，否则保留原 `.gpio` 初始化；全部 4 处手工 CS 的 `spi_config` 改用该宏。
  - sample 测试状态由 `spif_single_passthrough` 改为 `spif_multi_passthrough`（测试模式保持 `spif_monitor`）。
- 新增 `samples/.../boards/ls1028_evb_cpu1.overlay`（116 行）：
  - include `lsqsh_pinctrl_pfr_tpm.dtsi`；aliases 指向 `spifilter = &spif3`、`spifiltermaster = &spif1`、`spiflash = &flash3_0`；使能 `spif1` / `spif3`，关闭 `spif2` / `spif4`。
  - `spif3` / `spif4` 配置 quad 命令（`0xc2` / `0x38` / `0xff`）；`spi3` / `spi4` 配置 CS GPIO、DMA 与 flash 子节点（`flash3@0/1` 10 MHz；`flash4@0` 10 MHz、`flash4@1` 50 MHz），使能 `dmac1` / `dmac2`。
  - 保留 `#if 0` 的 SRAM 布局覆盖块，当前不生效。

### 3.7 LS_SDK：无 2026-12-14 之后更新

- `LS_SDK` 的 `prot_810_sdk` 分支当前仍指向 `de227234a62fb09a8dfc4ffaf6f1b6b975baf77d`（2026-12-07，`otbn: clamp P-521 pointops DMEM total to hardware capacity`），2026-12-14 之后无新提交。
- 该提交已在《2026-12-03-zephyr-release-notes-d32eabe-96953d.md》3.9 节说明。

## 4. 验证情况汇总

| 改动 | 验证方式 | 结论 / 备注 |
|---|---|---|
| OTBN 超时拆分与毫秒化 | 代码静态审阅；区间内未附构建/上板记录 | 未验证 |
| OTBN 线程锁与 handler 加锁 | 代码静态审阅；区间内未附构建/上板记录 | 未验证 |
| ECDSA / slot 服务端回调 | 代码静态审阅；区间内未附构建/上板记录 | 未验证 |
| `lsqsh_evb` UART disable pinctrl | 代码静态审阅；未附 DTS 构建记录 | 未验证；节点写法与 `ls1028_pinctrl.dtsi`、`prot_soc0_pinctrl.dtsi` 一致 |
| mctp 链接段 | 代码静态审阅；未附构建记录 | 未验证 |
| mbedTLS SHA-512 驱动 | 代码静态审阅；未附构建/上板记录 | 未验证 |
| pfr_tpm SPI 修复与 sample 修改 | 代码静态审阅；未附构建/上板记录 | 未验证 |
| LS_SDK | 无新提交 | 不适用 |

本区间未提供构建日志或上板验证记录；上述结论来自代码审阅与 DTS 静态核对。

## 5. 已知限制与未验证项

- OTBN 超时为破坏性 API 变更：`ls_otbn_session_acquire()` 超时参数由秒改为毫秒，直接调用者未同步修改会把等待时间缩小 1000 倍。
- 删除 `CONFIG_LS_OTBN_REQUEST_TIMEOUT_MS`、`LS_OTBN_SESSION_TIMEOUT_S` 与 `ls_otbn_deleg_budget_*` 接口；依赖这些符号或预算语义的代码需迁移到 `LS_OTBN_SESSION_REQUEST_TIMEOUT_MS` / `LS_OTBN_DELEG_REPLY_TIMEOUT_MS` 与 `ls_otbn_thread_lock()`。
- 回调指针无锁读取：必须在委托请求开始前或无请求在途时注册/清除；注销不会等待正在执行的回调，回调及其上下文需保持有效直到确认无请求可达。
- ECDSA/slot 回调运行在委托服务线程，默认栈 3072 B；软件实现或嵌套调用 OTBN/mbedtls 可能超栈，需提高 `CONFIG_LS_OTBN_DELEG_SERVER_STACK_SIZE`。
- 回调必须在客户端回复超时（`LS_OTBN_DELEG_REPLY_TIMEOUT_MS`，默认 120 s）内完成；超时后客户端返回失败，服务端回调仍会执行完。
- 回调内若自行调用 OTBN/mbedtls，需自行处理 OTBN 锁与会话；handler 不会为其取锁。
- 回调返回正值会被归一为 `LS_OTBN_ERR_PROTO`；其他非 `LS_OTBN_ERR_*` 负值经 `LS_OTBN_ERR_MBEDTLS` 透传，原值写入 `reply->arg[0]`。
- RSA modexp 与 wolfSSL 六个 handler 不提供软件回调；无回调时只能走 OTBN 硬件路径，线程锁超时返回 `LS_OTBN_ERR_TIMEOUT`。
- 线程锁与 session 共用递归 `otbn_lock`：同线程重复 `ls_otbn_thread_lock()` 或已持 session 时再取线程锁返回 `-EBUSY`；`ls_otbn_thread_unlock()` 对泄漏的内层 session 会强制清理。
- 委托客户端镜像上调用 `ls_otbn_thread_lock/unlock()` 返回 `-EPERM`。
- `LS_OTBN_DELEG_SESSION_TIMEOUT_MS` 支持 0 非阻塞；设为 0 时引擎繁忙的请求会立即失败并返回超时。
- 本区间全部改动未做构建/上板验证（含 ECDSA/slot 回调、线程锁、RSA/wolfSSL 服务端加锁、mbedtls SHA-512 多上下文并发、pfr_tpm SPI 切换与 sample 修改）。
- mbedTLS SHA-512：锁在 `starts` 获取并跨 `update` 保持到 `finish`/`free`；上下文 `starts` 后未 `finish`/`free` 会阻塞其他上下文；已持锁的 re-start 不重复加锁。
- pfr_tpm `spif_switch_to_master_handle()`：配对表命中但 check 设备未绑定时直接跳过 master 冲突检查；仅设备名不在配对表时断言。
- 新增 `ls1028_evb_cpu1.overlay` 仅针对 LS1028 EVB sample 场景；Zephyr 4.5 及以上需要显式 `cs_is_gpio`，Zephyr < 4.5 下 `SPIF_MANUAL_CS_INIT` 退回旧初始化。
- `lsqsh_evb` 启用 `CONFIG_PINCTRL` 时 UART 仍依赖 `default` / `disable` 双状态；未提供 disable 状态的板级覆盖会在构建期被 `BUILD_ASSERT` 拒绝。

## 6. 提交清单

### 6.1 OTBN 超时拆分与毫秒化（7 笔）

| 提交 | 说明 |
|---|---|
| `318b2f7e2b5` | soc: split otbn session and reply timeouts |
| `5237a04c725` | soc: switch otbn session timeout to milliseconds |
| `adff8d9aa39` | soc: use millisecond otbn session timeout |
| `34954ad2b13` | soc: use delegation reply timeout for ecdsa |
| `dbdbd64e22d` | soc: use delegation reply timeout for slot |
| `93b31ccaba3` | soc: use delegation reply timeout for rsa |
| `961636a4ea9` | soc: use delegation reply timeout for wolfssl |

### 6.2 OTBN 线程锁与超时配置（9 笔）

| 提交 | 说明 |
|---|---|
| `70adbcbe162` | soc: linkedsemi: otbn add thread lock api |
| `244fbc4c707` | soc: linkedsemi: otbn replace budget with thread lock |
| `547798406b1` | soc: linkedsemi: otbn update timeout configuration |
| `394e17da53e` | soc: linkedsemi: otbn expose thread lock api |
| `9748651c658` | soc: linkedsemi: otbn allow thread lock locally |
| `29d5a971c2b` | soc: linkedsemi: otbn document thread lock timeout |
| `a87b94b0589` | soc: linkedsemi: otbn lock rsa handlers locally |
| `938042295e1` | soc: linkedsemi: otbn lock wolfssl handlers locally |
| `343dc1fb6c7` | soc: linkedsemi: otbn update thread lock docs |

### 6.3 ECDSA / slot 服务端回调（36 笔）

| 提交 | 说明 |
|---|---|
| `547e5ca6dde` | soc: linkedsemi: otbn add slot soft adapter |
| `14e3cfc5870` | soc: linkedsemi: otbn declare server dispatch helper |
| `5a5ddb4820a` | soc: linkedsemi: otbn route slot timeout fallback |
| `657d400d5e4` | soc: linkedsemi: otbn declare slot soft sign hook |
| `bd9eb2c389a` | soc: linkedsemi: otbn build slot soft adapter |
| `3163c950901` | soc: linkedsemi: otbn update slot fallback config |
| `b1df3da61e3` | soc: linkedsemi: otbn document slot callback option |
| `853ecde6d6f` | soc: linkedsemi: otbn replace weak slot hook |
| `ecd9d5cc122` | soc: linkedsemi: otbn add slot callback registry |
| `49ec9cc5392` | soc: linkedsemi: otbn route soft sign to callback |
| `6a3ad8ca231` | soc: linkedsemi: otbn bypass lock for slot callback |
| `3314f58eeb7` | soc: linkedsemi: otbn update delegation callback docs |
| `fe068d41521` | soc: linkedsemi: otbn document ecdsa callback option |
| `13c6f756830` | soc: linkedsemi: otbn add ecdsa callback api |
| `26ec0f202a6` | soc: linkedsemi: otbn clarify slot callback takeover |
| `7def1e940a5` | soc: linkedsemi: otbn add ecdsa soft callbacks |
| `9a01b246c09` | soc: linkedsemi: otbn dispatch ecdsa callbacks first |
| `cc8083cd395` | soc: linkedsemi: otbn declare ecdsa soft helpers |
| `e1052e3b66e` | soc: linkedsemi: otbn store callbacks per op |
| `ee9c4b90ab2` | soc: linkedsemi: otbn route callbacks through handlers |
| `8d588862d97` | soc: linkedsemi: otbn add ecdsa callback timeout api |
| `834a333ee21` | soc: linkedsemi: otbn add slot callback timeout api |
| `c4dd978eb79` | soc: linkedsemi: otbn fall back on lock timeout |
| `7edd40f9058` | soc: linkedsemi: otbn fall back slot signing |
| `804f5db8edd` | soc: linkedsemi: otbn remove slot soft adapter |
| `197b1958df7` | soc: linkedsemi: otbn drop slot soft source |
| `e3efb6fa7fc` | soc: linkedsemi: otbn update callback kconfig |
| `fc06e3e5f88` | soc: linkedsemi: otbn update mbedtls kconfig |
| `eec1a9a1b69` | soc: linkedsemi: otbn add ecdsa callback server api |
| `f338b7c91e0` | soc: linkedsemi: otbn add slot callback server api |
| `b4b489ae073` | soc: linkedsemi: otbn store ecdsa callbacks in family |
| `b595ee76041` | soc: linkedsemi: otbn store slot callback in family |
| `7d7bbe4e9be` | soc: linkedsemi: otbn remove delegation callback registry |
| `bc9f2b1f932` | soc: linkedsemi: otbn simplify delegation op table |
| `b7bcb888e9d` | soc: linkedsemi: otbn update delegation kconfig help |
| `fefab74ca3e` | soc: linkedsemi: otbn update callback kconfig help |

### 6.4 其他（4 笔）

| 提交 | 说明 |
|---|---|
| `2eded61207c` | soc: compile qsh boot_cpu2 without boot_cpu2 config |
| `64f42da0e59` | boards: linkedsemi: add lsqsh uart disable pinctrl |
| `8385622f0f2` | fix mctp remove flash blank |
| `1d516af41de` | restore boot_cpu2 CONFIG_BOOT_CPU2 |

### 6.5 其他仓库（2026-12-14 之后）

| 仓库 / 分支 | 提交 | 说明 |
|---|---|---|
| `mbedtls` / `prot_810_mbedtls` | `92c3c571670` | sha512 update（houruiying，2026-12-25） |
| `mbedtls` / `prot_810_mbedtls` | `f461765a7f1` | Merge branch 'sha512_update' into 'linkedsemi'（ry hou，2026-12-25） |
| `pfr_tpm` / `prot_810_pfr_tpm` | `7875fd5893a` | spif_switch_to_mode fix change mode disable（Eunice，2026-12-15） |
| `pfr_tpm` / `prot_810_pfr_tpm` | `2fa8ba82abd` | 4.5 fix spi sample（Eunice，2026-12-15） |
| `LS_SDK` / `prot_810_sdk` | — | 无 2026-12-14 之后提交；当前仍为 `de227234a62`（2026-12-07） |

## 附录 A：改动文件索引（zephyr）

| 范围 | 文件 | 变更 |
|---|---|---|
| 板级 | `boards/linkedsemi/lsqsh_evb/lsqsh_evb_pinctrl.dtsi` | `+35 / -5` |
| OTBN 配置 | `soc/linkedsemi/lsqsh/otbn/Kconfig.default` | `+56 / -28` |
| OTBN 配置 | `soc/linkedsemi/lsqsh/otbn/Kconfig.mbedtls` | `+21 / -5` |
| OTBN 公共头 | `soc/linkedsemi/lsqsh/otbn/include/ls_otbn_config.h` | `+63 / -43` |
| ECDSA 代理头 | `soc/linkedsemi/lsqsh/otbn/include/mbedtls_otbn_ecdsa_mbox.h` | `+200 / -0` |
| ECDSA slot 头 | `soc/linkedsemi/lsqsh/otbn/include/mbedtls_otbn_ecdsa_slot_mbox.h` | `+105 / -1` |
| ECDSA 代理实现 | `soc/linkedsemi/lsqsh/otbn/mbedtls/mbedtls_otbn_ecdsa_mbox.c` | `+225 / -53` |
| ECDSA slot 实现 | `soc/linkedsemi/lsqsh/otbn/mbedtls/mbedtls_otbn_ecdsa_slot_mbox.c` | `+104 / -15` |
| RSA 代理实现 | `soc/linkedsemi/lsqsh/otbn/mbedtls/mbedtls_otbn_rsa_mbox.c` | `+19 / -6` |
| OTBN 公共实现 | `soc/linkedsemi/lsqsh/otbn/otbn_common.c` | `+91 / -78` |
| 委托传输 | `soc/linkedsemi/lsqsh/otbn/otbn_delegation.c` | `+23 / -23` |
| 委托内部头 | `soc/linkedsemi/lsqsh/otbn/otbn_delegation.h` | `+17 / -1` |
| wolfSSL 代理实现 | `soc/linkedsemi/lsqsh/otbn/wolfssl/wolfssl_otbn_crypto_mbox.c` | `+72 / -16` |
| MCTP | `subsys/pmci/mctp/CMakeLists.txt` | `+1 / -1` |

## 附录 B：关联仓库改动文件与关联提交

### B.1 其他仓库改动文件（2026-12-14 之后）

| 仓库 | 文件 | 变更 |
|---|---|---|
| mbedtls | `library/sha512_alt.c` | `+32 / -26` |
| pfr_tpm | `drivers/pfr/spi/spi_filter.c` | `+5 / -3` |
| pfr_tpm | `samples/spif_master_monitor_filter_passthrough_no_passthrough/boards/ls1028_evb_cpu1.overlay` | 新增 116 行 |
| pfr_tpm | `samples/spif_master_monitor_filter_passthrough_no_passthrough/src/main.c` | `+15 / -5` |

### B.2 关联提交（不在本区间）

| 主题 | 仓库（分支） | 提交 | 说明 |
|---|---|---|---|
| 上一份发布说明的结束提交 | zephyr（`prot_810_zephyr`） | `18e2c371ec7` | `fix_1028_uart_reboot_v2` 合入；本区间起点 |
| 上一份发布说明 | — | `attention/docx/update_statement/2026-12-14-zephyr-release-notes-857b252-18e2c37.md` | 覆盖 `857b252` ~ `18e2c371` |
| LS_SDK 当前固定 | LS_SDK（`prot_810_sdk`） | `de227234a62` | P-521 DMEM 容量修正；2026-12-14 后无新提交，见 12-03 发布说明 3.9 |
| mbedtls 基线 | mbedtls（`prot_810_mbedtls`） | `5d71b746fb7` | 2026-11-30 `update otbn timeout`；本次 `sha512 update` 的父提交 |
| pfr_tpm 基线 | pfr_tpm（`master`） | `be17c49227a` | 2026-11-06 `spif_test_full`；本次两笔提交的父提交 |
