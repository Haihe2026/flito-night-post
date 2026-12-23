# Night Post

![动画预览](preview.gif)

[有声短片](demo.mp4) · [大图](example.png) · [创作提示](prompts.md)

车站钟楼亮起灯，雪花掠过屋顶，黄铜信使在等末班车。只看正面，你猜它背着什么？

1. 按 Face，点 518 PNG，保存白底的 518 × 518 正面图。先画出你想象中的背面。
2. 拖动 Orbit 会暂停影片，并在当前角度基础上向任一侧转动最多半圈。观察外侧翅片、眼框和皮包的遮挡。按 Back 看封蜡。Cutout 保存当前视角的透明图。Face 与 Back 都会把手动角度归零。
3. 点 PLY cloud 导出原始模型从十二个方向可见的彩色点云。按小端二进制 PLY 打开，Y 向上，正脸朝 +Z。适当加大点的显示尺寸。文件只有 XYZ 和基础色 RGB，不含三角面、高斯参数、布景或高光。所有水平角度都看不到的区域可能留空。

另行使用 [Apple 研究代码](https://github.com/apple-aiml-research/ml-flito)时，只给白底正面图。先比侧面的轮廓，再看背面和原设计有何不同。同一张正脸可以对应许多合理的背面。检查翅片有没有断开，与检查模型能否猜出隐藏图案应分开做。

离线页面用正交射线计算已知椭球表面，另绘制有厚度的信封，不执行三维重建。上游[权重许可](https://huggingface.co/apple/FLiTo/blob/main/LICENSE)及依赖各有条件，默认去背景模型限非商业使用。本仓库不附带权重。

### 离线播放与对照

在渲染较慢的设备上，播放中的主体会切换到 480 像素预览。暂停即恢复完整细节。Save PNG 和 Cutout 都会暂停并保存 960 × 960 的图像。

下载 [index.html](index.html) 原文件，用电脑或手机浏览器打开。点画面暂停，拖进度条或聚焦后用方向键逐帧看。开启减弱动态效果时点 Play 播放。Sound 开关配乐，Save PNG 保存当前画面。

要做一张并排图，把[开场](before.png)和[第二视角](after.png)放进 [Teruns 前后对比工具](https://teruns.com/before-after-studio?utm_source=github&utm_medium=nightpost&utm_campaign=before-after-studio&utm_content=before-after-studio)，选择 Side by side，分别调整两张图使其完整显示，再导出 PNG。在线工具只负责拼图，场景、动画和音乐都由本地代码生成。

这是针对 [FLiTo](https://huggingface.co/apple/FLiTo) 的独立创作练习。片中画面均为程序原创，未调用该模型。离线操作无需账号或密钥。[MIT 许可](LICENSE) 仅覆盖本仓库原创内容。外部模型与服务按各自条款使用。
