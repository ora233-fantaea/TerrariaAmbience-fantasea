# 流式版本代码审计报告

| 项 | 值 |
|---|---|
| 日期 | 2026-12-01 |
| 分支 | `stream-1.4` |
| 审计基点 | `69e7f30` |
| 方式 | **纯静态代码审计**。未修改任何文件，未启动游戏/服务器，未做实机验证 |
| 范围 | `Sounds/Streaming/`（`OggStream` / `BlockQueue` / `StreamedAmbience`）、`AmbientHandler` 接线、`TerrariaAmbience.Unload` 释放路径 |

> 严重程度说明：P1 = 确定性缺陷，建议尽快修；P2 = 健壮性缺口，特定条件下才暴露；P3 = 性能与代码质量问题。

---

## P1：建议尽快修

### 1. 常驻兜底实例在模组卸载时完全不释放

- **位置**：`Sounds/Streaming/StreamedAmbience.cs:489-494`（`DisposeAll`）、`:289`（`Active.Add` 唯一入口）
- **问题**：`DisposeAll()` 只遍历 `Active`，而 `Active.Add` 只出现在 `EnsureWorker`。
  走 `ForceResident` 或失败降级的音轨**从不进入 `Active`**，全仓库也没有第二处逐条 `Dispose`。
- **后果**：每次重载模组泄漏一组仍在循环的原生 voice（最多 25 条）；
  若卸载时音量非零，还会留下停不掉的「幽灵声音」，直到重启游戏。
- **修复方向**：用静态注册表记录**所有构造出来的** `StreamedAmbience`（不只是有 worker 的），卸载时全部 `Dispose`。

### 2. 槽位耗尽没有淘汰策略

- **位置**：`StreamedAmbience.cs:277-281`（`EnsureWorker`）
- **问题**：
  - `Active.Count >= MaxActiveStreams`(8) 时直接放弃，`SlotRejections` **每帧递增**，计数器会膨胀到无意义。
  - `Active` 包含「正在淡出但还没归零」的流；`transitionHarshness` 越小淡出越慢（0.01 → 约 1.7 秒）。
  - 雨三条 + 风两条 + 森林昼夜交界两条在边界上可以叠到 8 条。
- **后果**：触顶期间新进入的群系床**完全静默**，直到有流淡出到 0。
  代码中没有实现注释里承诺的「超限时优先保留音量最高的一条」。
- **修复方向**：按 `_volume` 淘汰最低的一条，或把「正在淡出且音量低于阈值」的流提前回收；拒绝计数加节流。

### 3. 停机路径会阻塞主线程最长 500 ms

- **位置**：`StreamedAmbience.cs:402`（`StopWorker` 的 `worker.Join(WorkerJoinTimeoutMs)`）
- **问题**：每次淡出停机、换曲、回主菜单都走这里。
  已有记录表明 NVorbis 在损坏文件上会长时间阻塞（尾部 seek 卡死 >100 秒），
  只 seek 0 已降低风险，但「解码线程卡住 → 主线程跟着卡 500 ms」这条链仍然存在。
- **后果**：表现为一帧约半秒的顿挫。
- **修复方向**：不 Join，只设置停止令牌，让线程自行退出并由其 `finally` 释放资源。

---

## P2：健壮性缺口

### 4. `Thread.Start()` 一旦抛异常，该音轨永久卡死并占用槽位

- **位置**：`StreamedAmbience.cs:289-295`
- **问题**：先 `Active.Add`、再赋值 `_worker`、最后 `Start()`。
  `Start()` 抛异常后 `_worker` 非 null，之后每次 `EnsureWorker` 都在第一行 `if (_worker is not null) return;` 直接返回，
  `_readyForPlayback` 永远为 false。
- **后果**：该音轨永久静默，且槽位不释放。
- **修复方向**：try/catch 包裹，失败时回滚 `Active` 与 `_worker`，并走 `Fail()`。

### 5. 失败之后没有任何自愈路径

- **位置**：`StreamedAmbience.cs:426-427`（`_fallbackTried`）、`:162`（`ChangeTrack` 才复位 `_failed`）
- **问题**：设备热切换、驱动恢复、瞬时 IO 抖动之后，音轨既不会回到流式，也不会重试兜底。
- **后果**：只能等下一次换曲才能恢复。「设备热切换未测」在文档里是待办，代码层面同样没有恢复机制。

### 6. 常驻兜底从不停机

- **位置**：`StreamedAmbience.cs:175-179`
- **问题**：`ForceResident || _failed` 分支只在 `_volume > 0` 时创建 `_fallback`，音量归零后不 `Stop`。
- **后果**：25 条循环 voice 一旦响过就常驻混音（音量 0）。与旧 API 行为一致、**不算回归**，
  但与第 1 条叠加会放大卸载泄漏。

---

## P3：性能与代码质量

| # | 位置 | 问题 | 影响 |
|---|---|---|---|
| 7 | `StreamedAmbience.cs:236-239` | `ApplyInstanceState` 每帧无条件写 `Volume` 与 `Pitch`，后者触发 `Math.Pow` + 原生 `SetFrequencyRatio`，25 条 × 每帧 | 可省的原生调用；缓存上次值、变了再写即可 |
| 8 | `StreamedAmbience.cs:155-166` 与 `DecodeLoop` | `ChangeTrack` 与 zombie worker 之间存在 `_path` 竞态窗口 | 僵尸线程可能白解码一次；因 `token.Stop` 不会发布，**不会播错** |
| 9 | `Content/AmbientAndMore/AmbientHandler.cs:310` | 菜单里把 `PlayInMenu` 置 true 且永不复位 | 当前逻辑下无实际后果，属语义污染 |
| 10 | `Sounds/Streaming/OggStream.cs:65` | 循环长度以元数据 `TotalSamples` 为准 | `rain/light` 这类少报 448 帧的文件每圈少播尾部约 10 ms；已知限制，不影响听感 |

---

## 审计中确认**没有**问题的部分

| 项 | 结论 |
|---|---|
| `BlockQueue` 锁与块复用 | `SubmitBuffer` 同步拷贝完成后才 `Return`，不存在「归还后仍被设备读取」的竞争 |
| 跨线程发布 | `_readyForPlayback` / `_workerFailed` 为 volatile，写前先发数据、读后拿到数据，主线程能读到队列与格式字段 |
| 菜单停机 | `MaxVolume=0` + 每帧 `Update` 让流淡出并 `StopPlayback`，不会「退出世界后一直响」 |
| 循环接缝 | `ChooseSeamFrames` 保证 `w ≤ total/4`，不会出现接缝吃满整个循环的死循环；只 seek 0 + 顺序丢弃 W 帧，绕开 NVorbis 尾部定位缺陷 |
| 欠载恢复 | `Take()` 为 null 即跳出，设备继续播已有缓冲，解码追上后自动补块 |

---

## 分支里仍在的上游遗留（非本次流式改造引入）

| 项 | 位置 | 说明 |
|---|---|---|
| NPC 脚步恒为 0 | `Core/AmbientConfig.cs` `entityFootstepsVolume` | 标了 `[DefaultValue(true)]`，bool 无法转成 float，默认值失效 |
| 三种方块一步双播 | `Content/AmbientAndMore/FootstepHandler.cs` | `StoneBlocks ∩ SmoothStones = { Asphalt, Sunplate, Titanstone }` |
| 石质脚步「双撞」听感 | `Sounds/Custom/steps/stone/step1-8.ogg` | 8 条里 6 条在主峰后 13–65 ms 还有 −6.4 ~ −9.8 dB 的次峰，属素材特性 |

---

## 处理建议顺序

**1 → 3 → 2**：第 1 条是确定性的资源泄漏，第 3 条是可感知的卡顿，第 2 条是特定场景下的无声。
P2 三条可以在同一轮一起处理，P3 视情况顺带收尾。
