# dasheng-m4l

原创 Max for Live MIDI 设备合集。每个设备独立存放，同一设备的不同版本保留在同一目录。将所需的 `.amxd` 拖到 Ableton Live 的 MIDI 轨道即可使用。

| 设备 | 用途 | 默认发送目标 |
| --- | --- | --- |
| [Pulse Trigger](#pulse-trigger) | 在 Live 内手动或定时触发映射参数 | Live 设备参数 |
| [MaxBeat](#maxbeat) | 让外部程序跟随 Live 的播放状态和节拍 | `127.0.0.1:1080` |
| [MIDI OSC Bridge](#midi-osc-bridge) | 用指定 MIDI 音符触发外部事件 | `127.0.0.1:5000` |

## Pulse Trigger

[Pulse Trigger v0.1.amxd](Pulse%20Trigger/Pulse%20Trigger%20v0.1.amxd) 最初用于定期触发 SQ Sequencer 的 RandSteps，也可以映射到其他设备的参数。

1. 点击 **Map**，再点击目标参数。等待选择时可点 **Cancel** 取消。映射成功后按钮显示 **Linked**，**Target** 显示参数名。
2. 点击 **Trigger** 手动触发一次，或用 **Rate** 选择节拍间隔，开启 **Auto** 后跟随 Live 播放周期触发。
3. 点击 **×** 解除映射并关闭自动触发。

触发时会把参数推到最大值，约 12 毫秒后回到最小值。映射连续旋钮时请留意这个变化范围。

## MaxBeat

通过 OSC 向外部程序发送 Live 的播放状态和节拍，适合让舞台视觉跟随音乐。用 **Host** 和 **Port** 设置接收端。

- [MaxBeat V0.1.amxd](MaxBeat/MaxBeat%20V0.1.amxd) 提供播放状态 `/live_play` 和节拍 `/live_beat`，内部使用 1–8 循环计数器。
- [MaxBeat V0.2.amxd](MaxBeat/MaxBeat%20V0.2.amxd) 从 Live 同步信号直接读取节拍，保留上述地址，并增加速度 `/live_bpm`。需要同步 BPM 时选这个版本。

## MIDI OSC Bridge

[MIDI OSC Bridge.amxd](MIDI%20OSC%20Bridge/MIDI%20OSC%20Bridge.amxd) 将 MIDI 音符转换为 OSC 事件，同时把原始 MIDI 传给后续设备。可用底鼓和踩镲分别驱动两种视觉效果。

| MIDI 音符编号 | OSC 地址 |
| --- | --- |
| 36 | `/kick` |
| 42 | `/hit` |

当前版本只按音符编号筛选，松键也可能触发。事件发送到本机 UDP 端口 5000。界面的 **Host** 和 **Port** 连接到另一个发送对象，修改它们不会改变这两条消息的目的地。
