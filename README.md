# Deep视频生成AI · 同款 Web App

参照华为应用市场《Deep视频生成AI》的功能与视觉方向制作的 Web 演示版。深色流光界面、手机壳式布局，覆盖 AI 视频、AI 绘图、AI 音乐、AI 口播与智能助手五大创作场景。

**在线体验：** https://fanfan9396-oss.github.io/deep-video-ai/

**AI 成片：** https://fanfan9396-oss.github.io/deep-video-ai/showcase.mp4

**四模式全开：** https://fanfan9396-oss.github.io/deep-video-ai/all-models.mp4

![Deep视频生成AI 预览](./docs/preview-mobile.png)

## 已实现

- **AI 视频生成**：单图生成、双图互动、三图融合、文生视频四种模式
- **本地视频渲染**：上传图片后在浏览器 Canvas 中生成动态视频（WebM），带背景氛围音乐、转场与下载
- **一键成片**：一句故事种子 → 4 个分镜 → 12.8 秒短片
- **AI 绘图**：根据提示词和风格生成本地艺术海报，支持 4 张批量出图与下载
- **AI 音乐**：使用 Web Audio 离线合成原创旋律，支持试听与 WAV 导出
- **AI 口播**：数字人形象、文案输入、浏览器原生语音播报与字幕联动
- **智能助手**：DeepSeek R1 风格聊天界面、深度思考/联网搜索开关、本地演示回复
- **真实 API 可选**：在「我的 → API 设置」中填写 OpenAI 兼容接口，即可启用真实对话与绘图
- **响应式**：桌面端显示手机壳预览，移动端全屏自适应

## 本地运行

```bash
npm install
npm run dev
```

生产构建：

```bash
npm run build
npm run preview
```

## 技术栈

- React 18 + Vite 5
- Canvas `captureStream` + `MediaRecorder` 实现本地视频生成
- Web Audio `OfflineAudioContext` 实现本地音乐生成
- 无后端依赖；API Key 仅存放在浏览器 `localStorage`

> 演示版默认不上传任何素材，视频、音频与绘图处理均在本地浏览器完成。若填写了第三方 OpenAI 兼容接口，对话与绘图请求会直接发送到所填服务。
