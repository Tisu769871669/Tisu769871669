### 我出题，AI 作答，我批卷

我做的是定需求、定验收、协调多方：先说清什么事绝对不能出，再定及格线，让多个 AI 分工写、独立审查，最后看证据收不收。下面四个项目都是这么做出来的。

每个项目的做法、怎么验的、还没做到的部分，都在 **[作品集](https://tisu769871669.github.io/)** 里。

| 项目 | 要求 | 实测 |
| :-- | :-- | :-- |
| [**星露谷模组管家**](https://github.com/Tisu769871669/sdv-mod-manager)<br>Windows 桌面软件，Rust、Tauri、C# | 挪存档时程序被强行结束，不能丢数据 | 26 次中断，重开后数据都在（没测过断电） |
| [**Agent 并发网关**](https://github.com/Tisu769871669/openclaw-agent-pool-bridge)<br>Node.js，不依赖第三方包 | 客户再多，也不能串话 | 模拟 12 位客户 70 条消息，没有乱序和串话（没接真模型） |
| [**开口：英语口语教练**](https://github.com/Tisu769871669/oral-coach)<br>Python、wav2vec2、网页 | 和专家对不上的分数，不给人看 | 和专家打分的相关系数，第一版 0.602 没过 0.65 的线，重做后 0.790（单看儿童 0.640，没过） |
| [**舷窗 Porthole**](https://github.com/Tisu769871669/orca-porthole)<br>Orca 界面套件，JavaScript、Chrome 调试协议 | 换外观不能碰原程序，要能卸干净 | 在 Orca 1.4.324 里 33 项验收一次全过，卸载后没有残留（macOS 还没上真机） |
