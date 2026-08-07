# Hcomm 接口文档（批量写接口评审）

- **仓库**: [cann/asc-comm](https://gitcode.com/cann/asc-comm)
- **接口来源**:
  - 现有接口: [include/aicore/hcomm/hcomm.h (master)](https://gitcode.com/cann/asc-comm/blob/master/include/aicore/hcomm/hcomm.h)
  - Lock/Unlock 接口: [PR #66 feat(hcomm): add channel lock and unlock interfaces](https://gitcode.com/cann/asc-comm/merge_requests/66)
- **文档内容**: 第 1 章为当前已有接口；第 2 章为上次评审的批量写接口（WriteNbiPrepare / WriteNbiPrepareEnd）；第 3 章为本次评审新增的接口：批量句柄接口（MakeBatchHandle / WriteNbi / BatchCommit，含使用样例）、URMA 双边接口（SendNbi / SendWithImmNbi / ReceiveNbi）。

---

## 目录

- [1. 当前已有接口](#1-当前已有接口)
  - [1.1 Hcomm 类概述](#11-hcomm-类概述)
  - [1.2 Init](#12-init)
  - [1.3 WriteNbi](#13-writenbi)
  - [1.4 WriteValueNbi](#14-writevaluenbi)
  - [1.5 WriteReduceNbi](#15-writereducenbi)
  - [1.6 WriteWithNotifyNbi](#16-writewithnotifynbi)
  - [1.7 AtomicFAA](#17-atomicfaa)
  - [1.8 AtomicCAS](#18-atomiccas)
  - [1.9 ReadNbi](#19-readnbi)
  - [1.10 Commit](#110-commit)
  - [1.11 Drain](#111-drain)
  - [1.12 Lock（PR #66 新增）](#112-lockpr-66-新增)
  - [1.13 Unlock（PR #66 新增）](#113-unlockpr-66-新增)
- [2. 上次评审的接口（Prepare / PrepareEnd 方案）](#2-上次评审的接口prepare--prepareend-方案)
- [3. 本次评审的接口](#3-本次评审的接口)
  - [3.1 上次方案存在的问题](#31-上次方案存在的问题)
  - [3.2 批量句柄接口（BatchHandle）](#32-批量句柄接口batchhandle)
  - [3.3 URMA 双边接口（Send / Receive）](#33-urma-双边接口send--receive)

---

## 1. 当前已有接口

### 1.1 Hcomm 类概述

`Hcomm` 类提供一系列点到点通信原语接口，对标华为点到点通信 C++ 接口（包括 `WriteNbi`、`ReadNbi` 等）。

```cpp
namespace AscendC {

template <CommProtocol commProtocol = COMM_PROTOCOL_UBC_CTP>
class Hcomm;

} // namespace AscendC
```

| 模板参数 | 说明 |
| --- | --- |
| `commProtocol` | 使用的通信协议，默认 `COMM_PROTOCOL_UBC_CTP`（基于 URMA 实现） |

典型使用流程：

1. 创建 `Hcomm` 对象；
2. 初始化通信通道；
3. 通过对应接口异步下发通信任务，server 侦听到后立即开始组装并下发通信任务；
4. 若下发任务时 `commit` 为 `false`，调用 `Commit` 接口通知执行对应通信任务；
5. 调用 `Drain` 接口（阻塞）等待 server 完成对应通信任务。

---

### 1.2 Init

初始化 Hcomm workspace。提供两个重载：裸 UB 指针版本和 `LocalTensor` 版本。

```cpp
__aicore__ inline int32_t Init(__ubuf__ uint8_t* buff, uint32_t len);

template <typename T>
__aicore__ inline int32_t Init(const LocalTensor<T>& buff, uint32_t len);
```

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `buff` | 输入 | 调用者提供的 UB buffer（`LocalTensor` 版本要求起始地址 32 字节对齐） |
| `len` | 输入 | buffer 长度（字节） |

| 模板参数 | 说明 |
| --- | --- |
| `T` | `LocalTensor` 的元素类型（仅 `LocalTensor` 版本） |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**: URMA 会将 `buff` 按 32 字节对齐后作为临时 workspace 使用。

---

### 1.3 WriteNbi

Write 点到点通信算子的任务下发接口（任务内容：通过指定 channel 将长度为 `len` 的数据从 `src` 写到 `dst`）。

```cpp
template <
    bool commit = true, pipe_t commitPipe = PIPE_S, pipe_t reqPipe = PIPE_MTE3,
    auto const& config = URMA_DEFAULT_CFG>
__aicore__ inline int32_t WriteNbi(ChannelHandle channel, GM_ADDR dst, GM_ADDR src, uint64_t len);
```

| 模板参数 | 说明 |
| --- | --- |
| `commit` | `true`: 立即提交任务；`false`: 不立即提交（需后续调用 `Commit`），默认 `true` |
| `commitPipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |
| `reqPipe` | 请求使用的 pipe 类型，默认 `PIPE_MTE3` |
| `config` | URMA WQE 控制配置，仅 URMA 使用。默认：强序 + fence + 使能 CQE |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |
| `dst` | 输出 | 数据的目的地址 |
| `src` | 输入 | 数据的源地址 |
| `len` | 输入 | 写数据长度（字节） |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**: 必须在通道初始化后调用。

---

### 1.4 WriteValueNbi

inline Write 点到点通信算子的任务下发接口。源数据按值传入，内联携带在 WQE 中。

```cpp
template <
    typename T, bool commit = true, pipe_t commitPipe = PIPE_S, pipe_t reqPipe = PIPE_MTE3,
    auto const& config = URMA_INLINE_CFG>
__aicore__ inline int32_t WriteValueNbi(ChannelHandle channel, GM_ADDR dst, T value);
```

| 模板参数 | 说明 |
| --- | --- |
| `T` | 待写入的值类型 |
| `commit` | `true`: 立即提交任务；`false`: 不立即提交，默认 `true` |
| `commitPipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |
| `reqPipe` | 请求使用的 pipe 类型，默认 `PIPE_MTE3` |
| `config` | URMA WQE 控制配置，仅 URMA 使用。默认：强序 + fence + CQE + 使能 inline |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |
| `dst` | 输出 | 数据的目的地址 |
| `value` | 输入 | 待写入的内联值 |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**: 必须在通道初始化后调用。

---

### 1.5 WriteReduceNbi

write-with-reduce 点到点通信算子的任务下发接口。源数据在远端与目的数据做归约。

```cpp
template <
    typename T, HcommUrmaReduceOp reduceOp, bool commit = true, pipe_t commitPipe = PIPE_S,
    pipe_t reqPipe = PIPE_MTE3, auto const& config = URMA_DEFAULT_CFG>
__aicore__ inline int32_t WriteReduceNbi(ChannelHandle channel, GM_ADDR dst, GM_ADDR src, uint64_t count);
```

| 模板参数 | 说明 |
| --- | --- |
| `T` | 元素数据类型，支持 `int8_t`、`int16_t`、`int32_t`、`uint32_t`、`half`、`float`、`bfloat16_t` |
| `reduceOp` | 归约操作类型 |
| `commit` | `true`: 立即提交任务；`false`: 不立即提交，默认 `true` |
| `commitPipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |
| `reqPipe` | 请求使用的 pipe 类型，默认 `PIPE_MTE3` |
| `config` | URMA WQE 控制配置，仅 URMA 使用。默认：强序 + fence + 使能 CQE |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |
| `dst` | 输出 | 归约的远端目的地址 |
| `src` | 输入 | 归约的本端源地址 |
| `count` | 输入 | 参与归约的元素个数 |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**: 仅 UBC_CTP/URMA 路径支持该接口。

---

### 1.6 WriteWithNotifyNbi

Write-with-notify 点到点通信算子的任务下发接口。

```cpp
template <
    bool commit = true, pipe_t commitPipe = PIPE_S, pipe_t reqPipe = PIPE_MTE3,
    auto const& config = URMA_DEFAULT_CFG>
__aicore__ inline int32_t WriteWithNotifyNbi(
    ChannelHandle channel, GM_ADDR dst, GM_ADDR src, uint64_t len, GM_ADDR notifyAddr, uint64_t notifyVal);
```

| 模板参数 | 说明 |
| --- | --- |
| `commit` | `true`: 立即提交任务；`false`: 不立即提交，默认 `true` |
| `commitPipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |
| `reqPipe` | 请求使用的 pipe 类型，默认 `PIPE_MTE3` |
| `config` | URMA WQE 控制配置，仅 URMA 使用。默认：强序 + fence + 使能 CQE |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |
| `dst` | 输出 | 数据的目的地址 |
| `src` | 输入 | 数据的源地址 |
| `len` | 输入 | 写数据长度（字节） |
| `notifyAddr` | 输入 | 远端 notify 地址 |
| `notifyVal` | 输入 | 远端 notify 值 |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**: 必须在通道初始化后调用。

---

### 1.7 AtomicFAA

Fetch-and-add 点到点通信算子的任务下发接口。

```cpp
template <
    typename T, bool commit = true, pipe_t commitPipe = PIPE_S, pipe_t reqPipe = PIPE_MTE3,
    auto const& config = URMA_DEFAULT_CFG>
__aicore__ inline int32_t AtomicFAA(ChannelHandle channel, GM_ADDR dst, GM_ADDR fetchAddr, T addVal);
```

| 模板参数 | 说明 |
| --- | --- |
| `T` | 原子操作的数据类型，仅支持 `int32_t`、`uint32_t`、`int64_t`、`uint64_t` |
| `commit` | `true`: 立即提交任务；`false`: 不立即提交，默认 `true` |
| `commitPipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |
| `reqPipe` | 请求使用的 pipe 类型，默认 `PIPE_MTE3` |
| `config` | URMA WQE 控制配置，仅 URMA 使用。默认：强序 + fence + 使能 CQE |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |
| `dst` | 输出 | 数据的目的地址 |
| `fetchAddr` | 输出 | 存放原子加之前旧值的地址 |
| `addVal` | 输入 | 远端加操作的加数 |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**: 必须在通道初始化后调用。

---

### 1.8 AtomicCAS

Compare-and-swap 点到点通信算子的任务下发接口。

```cpp
template <
    typename T, bool commit = true, pipe_t commitPipe = PIPE_S, pipe_t reqPipe = PIPE_MTE3,
    auto const& config = URMA_DEFAULT_CFG>
__aicore__ inline int32_t AtomicCAS(ChannelHandle channel, GM_ADDR dst, GM_ADDR fetchAddr, T compareVal, T swapVal);
```

| 模板参数 | 说明 |
| --- | --- |
| `T` | 原子操作的数据类型，仅支持 `int32_t`、`uint32_t`、`int64_t`、`uint64_t` |
| `commit` | `true`: 立即提交任务；`false`: 不立即提交，默认 `true` |
| `commitPipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |
| `reqPipe` | 请求使用的 pipe 类型，默认 `PIPE_MTE3` |
| `config` | URMA WQE 控制配置，仅 URMA 使用。默认：强序 + fence + 使能 CQE |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |
| `dst` | 输出 | 数据的目的地址 |
| `fetchAddr` | 输出 | 存放 compare-and-swap 之前旧值的地址 |
| `compareVal` | 输入 | 与目的地址处的值进行比较的值 |
| `swapVal` | 输入 | 比较成功时换入目的地址的值 |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**: 必须在通道初始化后调用。

---

### 1.9 ReadNbi

Read 点到点通信算子的任务下发接口（任务内容：通过指定 channel 将长度为 `len` 的数据从 `src` 读到 `dst`）。

```cpp
template <
    bool commit = true, pipe_t commitPipe = PIPE_S, pipe_t reqPipe = PIPE_MTE3,
    auto const& config = URMA_DEFAULT_CFG>
__aicore__ inline int32_t ReadNbi(ChannelHandle channel, GM_ADDR dst, GM_ADDR src, uint64_t len);
```

| 模板参数 | 说明 |
| --- | --- |
| `commit` | `true`: 立即提交任务；`false`: 不立即提交，默认 `true` |
| `commitPipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |
| `reqPipe` | 请求使用的 pipe 类型，默认 `PIPE_MTE3` |
| `config` | URMA WQE 控制配置，仅 URMA 使用。默认：强序 + fence + 使能 CQE |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |
| `dst` | 输出 | 数据的目的地址 |
| `src` | 输入 | 数据的源地址 |
| `len` | 输入 | 读数据长度（字节） |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**: 必须在通道初始化后调用。

---

### 1.10 Commit

通知 channel 上已提交的任务可以执行（配合各下发接口 `commit = false` 使用）。

```cpp
template <pipe_t pipe = PIPE_S>
__aicore__ inline int32_t Commit(ChannelHandle channel);
```

| 模板参数 | 说明 |
| --- | --- |
| `pipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |

- **返回值**: `0` 表示成功，`-1` 表示失败。

---

### 1.11 Drain

阻塞 AI Core 并排空 channel 上已提交的通信任务，直至处理完成。

```cpp
template <pipe_t pipe = PIPE_MTE3>
__aicore__ inline int32_t Drain(ChannelHandle channel);
```

| 模板参数 | 说明 |
| --- | --- |
| `pipe` | drain 使用的 pipe 类型，默认 `PIPE_MTE3` |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |

- **返回值**: `0` 表示成功；非 0 表示失败。对于 `COMM_PROTOCOL_UBC_CTP`，直接返回底层 CQ 轮询的错误码。

---

### 1.12 Lock（PR #66 新增）

获取 channel 的跨 AI Core 锁。

```cpp
__aicore__ inline int32_t Lock(ChannelHandle channel);
```

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**:
  - 仅 Ascend 950 上的 `COMM_PROTOCOL_UBC_CTP` 支持（通过编译期断言限制）；
  - 阻塞直至获取到锁，不保证各 AI Core 之间的获取顺序；
  - 所有更新 channel 状态的访问都必须由 `Lock`/`Unlock` 保护。
- **实现要点**（摘自 PR 描述）: `AtomicCas(0 -> 1)` 自旋 → `Nop<800>()` → `DataSyncBarrier<DDR>`；锁字段固定在 `ChannelEntity` 偏移 192 处（`uint32_t`），与四个计数器隔离至少一个缓存行，`ChannelEntity` 大小保持 256B、已有字段偏移不变。

---

### 1.13 Unlock（PR #66 新增）

刷新 channel 状态并释放其跨 AI Core 锁。

```cpp
__aicore__ inline int32_t Unlock(ChannelHandle channel);
```

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**:
  - 仅 Ascend 950 上的 `COMM_PROTOCOL_UBC_CTP` 支持；
  - 必须由成功获取到该 channel 锁的 AI Core 调用，且在最后一次更新 channel 状态的操作之后调用。
- **实现要点**（摘自 PR 描述）: `CacheWriteThrough` 四个计数器 → `DataSyncBarrier<DDR>` → `AtomicExch(lock, 0)`。

---

## 2. 上次评审的接口（Prepare / PrepareEnd 方案）

上次评审提出的批量写方案由两个接口组成：`WriteNbiPrepare` 用于将任务描述积攒到 UB buff 中，`WriteNbiPrepareEnd` 用于通过 MTE3 搬运将 buff 中的数据从 UB 搬到 SQ。

### 2.1 WriteNbiPrepare

将一次 Write 任务积攒到调用者提供的 UB buff 中（不立即下发）。

```cpp
template <auto const& config = URMA_DEFAULT_CFG>
__aicore__ inline int32_t WriteNbiPrepare(
    ChannelHandle channel, GM_ADDR dst, GM_ADDR src, uint64_t len, __ubuf__ uint8_t* buff, uint32_t buffLen);
```

| 模板参数 | 说明 |
| --- | --- |
| `config` | URMA WQE 控制配置，仅 URMA 使用。默认 `URMA_DEFAULT_CFG` |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |
| `dst` | 输出 | 数据的目的地址 |
| `src` | 输入 | 数据的源地址 |
| `len` | 输入 | 写数据长度（字节） |
| `buff` | 输入 | 调用者提供的用于积攒任务的 UB buffer |
| `buffLen` | 输入 | UB buffer 长度（字节） |

- **返回值**: `0` 表示成功，`-1` 表示失败。

### 2.2 WriteNbiPrepareEnd

结束积攒，通过 MTE3 搬运将 buff 中积攒的数据从 UB 搬到 SQ 并（可选）提交。

```cpp
template <bool commit = true, pipe_t commitPipe = PIPE_S, pipe_t reqPipe = PIPE_MTE3>
__aicore__ inline int32_t WriteNbiPrepareEnd(ChannelHandle channel, __ubuf__ uint8_t* buff);
```

| 模板参数 | 说明 |
| --- | --- |
| `commit` | `true`: 立即提交任务；`false`: 不立即提交，默认 `true` |
| `commitPipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |
| `reqPipe` | 请求（MTE3 搬运）使用的 pipe 类型，默认 `PIPE_MTE3` |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |
| `buff` | 输入 | 积攒任务所使用的 UB buffer（与 `WriteNbiPrepare` 传入的一致） |

- **返回值**: `0` 表示成功，`-1` 表示失败。

---

## 3. 本次评审的接口

### 3.1 上次方案存在的问题

上面 Prepare / PrepareEnd 方案存在两个问题：

1. **接口数量膨胀**：后续每类接口（Write、WriteValue、WriteReduce、WriteWithNotify、Read、Atomic 等）都要新增 Prepare / PrepareEnd 两个接口，接口数量较大；
2. **达不到极致性能**：每次 Prepare 均需携带并解析 `channel` / `buff` / `buffLen` 等上下文，热路径上的重复计算无法消除。

基于上述考虑，本次评审计划改为 BatchHandle 方案：先通过 `MakeBatchHandle` 一次性绑定 channel、目的/源基地址与 UB 积攒 buffer，以模板化返回值形式得到批量句柄（`auto h = MakeBatchHandle(...)`，句柄类型 `T` 为模板参数，缺省值根据 `Hcomm` 类模板参数 `commProtocol` 自动推导，调用侧无需显式指定，不再使用出参）；随后热路径上的 `WriteNbi` 以模板参数 `T` 接收该句柄，只携带最小参数进行积攒；最后 `BatchCommit` 一次性搬运并提交。

### 3.2 批量句柄接口（BatchHandle）

#### 3.2.1 MakeBatchHandle

创建批量句柄：将通信通道、目的/源基地址与调用者提供的 UB 积攒 buffer 绑定到一个批量句柄上，并以返回值形式返回该句柄。句柄类型（出参）定义为模板参数 `T`，其缺省值根据 `Hcomm` 类模板参数 `commProtocol` 自动推导，调用侧无需显式指定。

```cpp
template <typename T, auto const& config = URMA_DEFAULT_CFG>
__aicore__ inline T MakeBatchHandle(
    ChannelHandle channel, GM_ADDR dst, GM_ADDR src, __ubuf__ uint8_t* buff, uint32_t buffLen);
```

| 模板参数 | 说明 |
| --- | --- |
| `T` | 批量句柄类型（返回值类型）。缺省值根据类模板参数 `commProtocol` 推导：`COMM_PROTOCOL_UBC_CTP` 时为 `UbcCtpChannelHandle`，`COMM_PROTOCOL_ROCE` 时为 `RoceChannelHandle`，一般无需显式指定 |
| `config` | URMA WQE 控制配置，仅 URMA 使用。默认 `URMA_DEFAULT_CFG` |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄（须已完成初始化） |
| `dst` | 输入 | 数据的目的基地址 |
| `src` | 输入 | 数据的源基地址 |
| `buff` | 输入 | 调用者提供的用于积攒批量任务的 UB buffer |
| `buffLen` | 输入 | UB buffer 长度（字节），决定一批可积攒的任务数上限 |

- **返回值**: 类型为模板参数 `T` 的批量句柄对象，调用侧使用 `auto` 接收：`auto h = MakeBatchHandle(...)`。该句柄后续作为 `WriteNbi` / `BatchCommit` 的模板入参 `T` 的实参传入。
- **说明**: 句柄以模板化返回值而非出参形式给出，绑定信息可在编译期随句柄类型携带，利于热路径消除重复计算；协议扩展时只需为新协议增加对应的句柄类型映射，复用同一个 `MakeBatchHandle` 入口，避免接口数量膨胀。

**T 的推导设计**（对外接口签名不变，仅为 `T` 提供由 `commProtocol` 决定的缺省值）：

`Hcomm` 类模板参数 `commProtocol`（`template <CommProtocol commProtocol = COMM_PROTOCOL_UBC_CTP> class Hcomm`）通过 traits 映射到对应的批量句柄类型：

| `commProtocol` | 推导出的 `T` |
| --- | --- |
| `COMM_PROTOCOL_UBC_CTP` | `UbcCtpChannelHandle` |
| `COMM_PROTOCOL_ROCE` | `RoceChannelHandle` |

```cpp
// 协议 -> 批量句柄类型的编译期映射
template <CommProtocol commProtocol>
struct BatchHandleTraits;

template <>
struct BatchHandleTraits<COMM_PROTOCOL_UBC_CTP> {
    using Type = UbcCtpChannelHandle;
};

template <>
struct BatchHandleTraits<COMM_PROTOCOL_ROCE> {
    using Type = RoceChannelHandle;
};

// Hcomm<commProtocol> 内部实际声明：T 缺省为 traits 映射结果，对外签名不变
template <typename T = typename BatchHandleTraits<commProtocol>::Type, auto const& config = URMA_DEFAULT_CFG>
__aicore__ inline T MakeBatchHandle(
    ChannelHandle channel, GM_ADDR dst, GM_ADDR src, __ubuf__ uint8_t* buff, uint32_t buffLen);
```

因此调用侧无需显式指定句柄类型：

```cpp
Hcomm<COMM_PROTOCOL_UBC_CTP> hcomm;
auto h = hcomm.MakeBatchHandle(channel, dstBase, srcBase, buff, BATCH_BUFF_LEN);  // T 推导为 UbcCtpChannelHandle
```

#### 3.2.2 WriteNbi（批量句柄重载）

批量 Write 任务积攒接口：将一次 Write 任务积攒到句柄 `h` 绑定的 UB buff 中，不立即下发。热路径上仅携带最小参数，追求极致性能。

```cpp
template <typename T>
__aicore__ inline int32_t WriteNbi(T h, GM_ADDR dst, GM_ADDR src, uint64_t len);
```

| 模板参数 | 说明 |
| --- | --- |
| `T` | 批量句柄类型，由 `MakeBatchHandle` 的返回值自动推导，调用侧无需显式指定 |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `h` | 输入 | 批量句柄（由 `MakeBatchHandle` 返回） |
| `dst` | 输出 | 数据的目的地址 |
| `src` | 输入 | 数据的源地址 |
| `len` | 输入 | 写数据长度（字节） |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**: 必须在 `MakeBatchHandle` 成功之后调用；积攒的任务数受 `buffLen` 限制。

#### 3.2.3 BatchCommit

批量提交接口：通过 MTE3 搬运将句柄 `h` 上积攒的任务从 UB 搬到 SQ 并提交执行。

```cpp
template <typename T, pipe_t pipe = PIPE_S>
__aicore__ inline int32_t BatchCommit(T h);
```

| 模板参数 | 说明 |
| --- | --- |
| `T` | 批量句柄类型，由 `MakeBatchHandle` 的返回值自动推导，调用侧无需显式指定 |
| `pipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `h` | 输入 | 批量句柄（由 `MakeBatchHandle` 返回） |

- **返回值**: `0` 表示成功，`-1` 表示失败。

#### 3.2.4 使用样例

样例流程：a) 申请 UB buff 空间 → b) `MakeBatchHandle` → c) 循环 1000 次 `WriteNbi` 积攒任务 → d) `BatchCommit` 一次性提交。

```cpp
#include "aicore/hcomm/hcomm.h"

using namespace AscendC;

constexpr uint32_t BATCH_BUFF_LEN = 8 * 1024;  // UB 积攒 buffer 大小（字节）
constexpr uint32_t BATCH_TASK_NUM = 1000;      // 一批积攒的 Write 任务数
constexpr uint64_t DATA_LEN = 512;             // 每个任务的写数据长度（字节）

__aicore__ inline void BatchWriteExample(ChannelHandle channel, GM_ADDR dstBase, GM_ADDR srcBase)
{
    Hcomm<COMM_PROTOCOL_UBC_CTP> hcomm;

    // a) 申请 UB buff 空间（通过 TPipe/TBuf 从 UB 上分配）
    TPipe pipe;
    TBuf<TPosition::VECCALC> batchBuf;
    pipe.InitBuffer(batchBuf, BATCH_BUFF_LEN);
    __ubuf__ uint8_t* buff = (__ubuf__ uint8_t*)batchBuf.Get<uint8_t>().GetPhyAddr();

    // b) 创建批量句柄：绑定 channel、目的/源基地址与 UB 积攒 buffer，句柄以返回值形式获得，
    //    句柄类型 T 由 Hcomm 的类模板参数 commProtocol 自动推导（此处为 UbcCtpChannelHandle），无需显式指定
    auto h = hcomm.MakeBatchHandle(channel, dstBase, srcBase, buff, BATCH_BUFF_LEN);

    // c) 热路径循环积攒：任务只写入 UB buff，不触发下发（句柄类型 T 自动推导）
    for (uint32_t i = 0; i < BATCH_TASK_NUM; ++i) {
        hcomm.WriteNbi(h, dstBase + i * DATA_LEN, srcBase + i * DATA_LEN, DATA_LEN);
    }

    // d) 批量提交：通过 MTE3 搬运将 UB buff 中积攒的任务一次性搬到 SQ 并提交执行
    hcomm.BatchCommit(h);

    // 等待本 channel 上的通信任务全部完成
    hcomm.Drain(channel);
}
```

说明：

- **a) 申请 UB buff 空间**：样例中通过 `TPipe::InitBuffer` + `TBuf` 从 UB 分配 `BATCH_BUFF_LEN` 字节，也可以直接传入其他方式获得的 `__ubuf__ uint8_t*` 地址；buffer 大小决定一批可积攒的任务数上限。
- **b) MakeBatchHandle**：一次性完成 channel、目的/源基地址与 UB buffer 的绑定，句柄以返回值形式（`auto h = ...`）获得，不再使用出参；句柄类型 `T` 由 `Hcomm` 的类模板参数 `commProtocol` 自动推导（样例中 `COMM_PROTOCOL_UBC_CTP` 推导为 `UbcCtpChannelHandle`），调用侧无需显式指定；之后热路径无需再传递这些上下文。
- **c) WriteNbi 循环**：1000 次调用均只做 UB 内的任务积攒，句柄通过模板入参 `T` 传入并自动推导，参数最少、无提交动作，达到极致性能。
- **d) BatchCommit**：一次 MTE3 搬运把整批任务从 UB 搬到 SQ 并提交，替代原方案中的 `WriteNbiPrepareEnd`；如需等待执行完成，再调用 `Drain`。

### 3.3 URMA 双边接口（Send / Receive）

#### 3.3.1 SendNbi

Send 点到点通信算子的任务下发接口（任务内容：通过指定 channel 将本端 `src` 处长度为 `len` 的数据发送到对端，数据落点由对端通过 `ReceiveNbi` 预投递的接收 buffer 决定）。

```cpp
/*!
 * @class Hcomm
 * @brief The task launching interface of the Send point-to-point communication operator.
 *        (task content: Send data of length len from local src to the peer through the specified channel.
 *        The destination address is determined by the receive buffer posted by the peer via ReceiveNbi.)
 * @tparam commit: true/false true: commit the task immediately; false: do not commit immediately.
 * @tparam commitPipe: The pipe type to use for commit, PIPE_S supported as default.
 * @tparam reqPipe: The pipe type to use for req, PIPE_MTE3 supported as default.
 * @tparam config: URMA WQE control config, only used by URMA. Default: strongly ordered + fence + CQE enabled.
 * @param [in] channel: The handle of the communication channel.
 * @param [in] src: The local source address of the data.
 * @param [in] len: The length of the data to send, using byte as the basic unit.
 * @return 0 indicates success and -1 indicates failure.
 * @note Only the UBC_CTP/URMA path supports this interface. Must be called after channel initialization.
 *       The peer must have posted a matching receive buffer (ReceiveNbi) with a length no smaller than len,
 *       otherwise the send fails on the remote side.
 */
template <
    bool commit = true, pipe_t commitPipe = PIPE_S, pipe_t reqPipe = PIPE_MTE3,
    auto const& config = URMA_DEFAULT_CFG>
__aicore__ inline int32_t SendNbi(ChannelHandle channel, GM_ADDR src, uint64_t len);
```

| 模板参数 | 说明 |
| --- | --- |
| `commit` | `true`: 立即提交任务；`false`: 不立即提交（后续调用 `Commit`），默认 `true` |
| `commitPipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |
| `reqPipe` | 请求使用的 pipe 类型，默认 `PIPE_MTE3` |
| `config` | URMA WQE 控制配置，默认：强序 + fence + 使能 CQE |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |
| `src` | 输入 | 数据的本端源地址 |
| `len` | 输入 | 发送数据长度（字节） |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**: 仅 UBC_CTP/URMA 路径支持；必须在通道初始化后调用；对端须已通过 `ReceiveNbi` 投递长度不小于 `len` 的接收 buffer，否则发送在远端失败。

#### 3.3.2 SendWithImmNbi

Send-with-immediate 点到点通信算子的任务下发接口（任务内容：在 `SendNbi` 语义基础上，随 WQE 携带一个立即数 `immData`，随对端的接收完成一并交付给对端）。

```cpp
/*!
 * @class Hcomm
 * @brief The task launching interface of the Send-with-immediate point-to-point communication operator.
 *        (task content: Send data of length len from local src to the peer through the specified channel,
 *        with an immediate value carried in the WQE and delivered to the peer along with the receive
 *        completion.)
 * @tparam commit: true/false true: commit the task immediately; false: do not commit immediately.
 * @tparam commitPipe: The pipe type to use for commit, PIPE_S supported as default.
 * @tparam reqPipe: The pipe type to use for req, PIPE_MTE3 supported as default.
 * @tparam config: URMA WQE control config, only used by URMA. Default: strongly ordered + fence + CQE enabled.
 * @param [in] channel: The handle of the communication channel.
 * @param [in] src: The local source address of the data.
 * @param [in] len: The length of the data to send, using byte as the basic unit.
 * @param [in] immData: The immediate value delivered to the peer along with the receive completion.
 * @return 0 indicates success and -1 indicates failure.
 * @note Only the UBC_CTP/URMA path supports this interface. Must be called after channel initialization.
 *       The peer must have posted a matching receive buffer (ReceiveNbi) with a length no smaller than len,
 *       otherwise the send fails on the remote side. The peer obtains immData from the matching receive
 *       completion after Drain returns.
 */
template <
    bool commit = true, pipe_t commitPipe = PIPE_S, pipe_t reqPipe = PIPE_MTE3,
    auto const& config = URMA_DEFAULT_CFG>
__aicore__ inline int32_t SendWithImmNbi(ChannelHandle channel, GM_ADDR src, uint64_t len, uint64_t immData);
```

| 模板参数 | 说明 |
| --- | --- |
| `commit` | `true`: 立即提交任务；`false`: 不立即提交（后续调用 `Commit`），默认 `true` |
| `commitPipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |
| `reqPipe` | 请求使用的 pipe 类型，默认 `PIPE_MTE3` |
| `config` | URMA WQE 控制配置，默认：强序 + fence + 使能 CQE |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |
| `src` | 输入 | 数据的本端源地址 |
| `len` | 输入 | 发送数据长度（字节） |
| `immData` | 输入 | 随接收完成交付给对端的立即数 |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**: 仅 UBC_CTP/URMA 路径支持；必须在通道初始化后调用；对端须已通过 `ReceiveNbi` 投递长度不小于 `len` 的接收 buffer，否则发送在远端失败；对端在 `Drain` 返回后从匹配的接收完成中获取 `immData`。

#### 3.3.3 ReceiveNbi

Receive 点到点通信算子的任务下发接口（任务内容：通过指定 channel 在本端 `dst` 处投递长度为 `len` 的接收 buffer，用于匹配对端的 Send）。

```cpp
/*!
 * @class Hcomm
 * @brief The task launching interface of the Receive point-to-point communication operator.
 *        (task content: Post a receive buffer of length len at dst to match a Send from the peer
 *        through the specified channel.)
 * @tparam commit: true/false true: commit the task immediately; false: do not commit immediately.
 * @tparam commitPipe: The pipe type to use for commit, PIPE_S supported as default.
 * @tparam reqPipe: The pipe type to use for req, PIPE_MTE3 supported as default.
 * @tparam config: URMA WQE control config, only used by URMA. Default: strongly ordered + fence + CQE enabled.
 * @param [in] channel: The handle of the communication channel.
 * @param [out] dst: The local destination address to receive the data.
 * @param [in] len: The length of the receive buffer, using byte as the basic unit.
 * @return 0 indicates success and -1 indicates failure.
 * @note Only the UBC_CTP/URMA path supports this interface. Must be called after channel initialization.
 *       Receive buffers are matched with peer sends in posting order; the buffer must be posted before the
 *       matching send arrives. Call Drain to wait for the receive completion before consuming the data.
 */
template <
    bool commit = true, pipe_t commitPipe = PIPE_S, pipe_t reqPipe = PIPE_MTE3,
    auto const& config = URMA_DEFAULT_CFG>
__aicore__ inline int32_t ReceiveNbi(ChannelHandle channel, GM_ADDR dst, uint64_t len);
```

| 模板参数 | 说明 |
| --- | --- |
| `commit` | `true`: 立即提交任务；`false`: 不立即提交（后续调用 `Commit`），默认 `true` |
| `commitPipe` | commit 使用的 pipe 类型，默认 `PIPE_S` |
| `reqPipe` | 请求（下发 RQE）使用的 pipe 类型，默认 `PIPE_MTE3` |
| `config` | URMA WQE 控制配置，默认：强序 + fence + 使能 CQE |

| 参数 | 方向 | 说明 |
| --- | --- | --- |
| `channel` | 输入 | 通信通道句柄 |
| `dst` | 输出 | 接收数据的本端目的地址 |
| `len` | 输入 | 接收 buffer 长度（字节） |

- **返回值**: `0` 表示成功，`-1` 表示失败。
- **约束**: 仅 UBC_CTP/URMA 路径支持；必须在通道初始化后调用；接收 buffer 与对端 Send 按投递顺序匹配，须在匹配的 Send 到达前完成投递；消费 `dst` 数据前须先调用 `Drain` 等待接收完成。

**Send / Receive 设计要点**：

1. **命名**：沿用 `Nbi`（non-blocking interface）后缀，与 `WriteNbi` / `ReadNbi` 对齐；带立即数版本命名为 `SendWithImmNbi`，与 `WriteWithNotifyNbi` 的 "WithXxx" 风格一致。
2. **参数形态与单边接口的差异**：Send/Receive 为双边语义，`SendNbi` 只有 `src` 没有 `dst`（数据落点由对端 `ReceiveNbi` 预投递的接收 buffer 决定）；`ReceiveNbi` 只有 `dst` 没有 `src`。其余风格与 `WriteNbi` 完全一致。
3. **模板参数**：保持 `commit / commitPipe / reqPipe / config` 四件套不变。Send 走 SQ、Receive 走 RQ，但下发（`reqPipe` MTE3 搬 WQE）和门铃提交（`commitPipe`）的流水线机制相同，签名对称，便于用户记忆。
4. **完成语义**：两者都通过既有 `Commit`（`commit = false` 时）和 `Drain` 闭环，不新增等待接口。
5. **协议约束**：仅 UBC_CTP/URMA 路径支持（与 `WriteReduceNbi` 的写法一致），实现上可用编译期断言限制（与 PR #66 的 Lock/Unlock 做法相同）。
6. **可扩展性**：如后续需要批量积攒版本，按 BatchHandle 方案增加受 `IsBatchHandle` 约束的同名重载 `SendNbi(T h, GM_ADDR src, uint64_t len)` / `ReceiveNbi(T h, GM_ADDR dst, uint64_t len)` 即可，对外接口名不膨胀。
