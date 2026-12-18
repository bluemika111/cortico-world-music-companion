# CHANGELOG

## 0.4.0

- 扩展中文名改为「一起听音乐」，加图标 `assets/icon.png`，WebUI 里的 World 名按语言显示。
- 事件按外部事件投递：`origin: 'external'`，进 `external_event_frame` 投递区，不冒充内部通知。
- `musiccompanion.note` 带 `snapshot` 标签。
- 补声明 `injection-risk` 标签：曲目与歌词的第三方文字随事件进入对话。
- 补 `CLAUDE.md`，`files` 加入 `assets`。

## 0.3.0

按 Cortico 扩展市场的审查意见改三处。

**BREAKING CHANGE:** World id 从 `music` 改为 `musiccompanion`，配置段从 `worlds.music.*`
改为 `worlds.musiccompanion.*`，工具名从 `music_*` 改为 `companion_*`，事件类型从 `music.*`
改为 `musiccompanion.*`。旧 id 与已有的 `cortico-world-music` 撞名，Cortico 遇到两个同 id
的扩展只加载先加载的那个，两个包装不到一起。

迁移：把部署 `config.json` 里 `worlds.music` 这一整个对象改名为 `worlds.musiccompanion`，
其余键不动。索引里没有别的 World 用过旧名，改完重启即恢复原来的启用状态与配置。

- 歌词请求的 User-Agent 改为本包自己的仓库地址，不再指向扩展市场的索引仓。
- 启用内核进程日志通道的代码在 0.1.1 已整套移除，本版无残留。若你在 0.1.0 里用管理员
  模式跑过，那条通道可能还开着，可以这样关回去：
  `wevtutil sl Microsoft-Windows-Kernel-Process/Analytic /e:false`

## 0.2.0

加上她自己的音乐感受与口味。

- `music_feel(verdict, note?)`：记下她对此刻这首歌的态度（`like` / `dislike`）与一句自己的话。
  同一首再记会覆盖上一次。
- `music_taste(days)`：读回她表过态的歌、喜欢的歌手，全部是她自己的原话。
- 事件正文末尾会带上她以前对同一首说过的那句，写成「你以前对这首说过：……」。
- 记录写在数据目录的 `music-taste.jsonl`。World 只做机械记录与回读，不推断、不评分、
  不生成性格画像；因此本包新增 `internal-state` 标签。

## 0.1.1

修「读不到媒体会话」：探测子进程起不来一次就永久放弃，现在会自己恢复。

- World 启动不再等探测就绪；失败后退避一分钟重试，面板的「扫描播放器」则立刻重试。
- 子进程连续三次采样失败就换一个新的。
- 去掉内核进程提供者的订阅：启用它的 analytic 通道要跑 `wevtutil sl … /e:true`，这条命令在
  部分机器上即使提权也会一直挂住。它又跑在命令循环之前，一挂住，整个探测就再也接不到请求——
  外部表现正是面板说「读不到媒体会话」。进程启动检测改为相邻两次进程名单的差分。
- `powershell.exe` 改用绝对路径。宿主是 Electron 应用，它的 PATH 里不一定有
  `System32\WindowsPowerShell\v1.0`。
- 面板把失败原因直接显示出来，不再只说「读不到媒体会话」。

## 0.1.0

首次发布，世界名「音乐伙伴」（Music Companion）。

- 读系统媒体会话（SMTC）报出歌名、歌手、专辑、来源应用与播放进度。
- 以 `AUDCLNT_STREAMFLAGS_LOOPBACK` 从默认输出设备抓取 PCM，每 12 秒压成一段听感摘要：
  响度、峰值、动态范围、低/中/高频能量占比、过零率、节拍估计与置信度。
- 向 LRCLIB 同步带时间轴的歌词，对齐到播放进度，只给出正在唱的一句与下一句；可关闭。
- 事件：开始播放、换歌、暂停、继续、结束、定期摘要，以及「播放器说在放但抓不到声音」。
- 工具：`music_now`、`music_lyrics`、`music_history`。`music_lyrics` 只给当前这一段，不给全文。
- 面板「播放器」：列出此刻被识别到的播放器，勾选决定只认哪些来源。
- 进程启动检测按进程名单的相邻两次快照做差分。
- 外部文本（曲目与歌词）在进入正文前过白名单：剥掉控制与重排字符、卡长度、
  形状异常时整段弃用并降级，不让可疑内容进上下文。
- Windows 专用；需要系统自带的 Windows PowerShell 5.1，不需要额外运行时或原生模块。
