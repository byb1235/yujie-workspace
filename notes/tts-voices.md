# 壁纸音色方案调研（2026-12-23）

在 GitHub 上查找中文 TTS 方案，为互动壁纸增加音色选择。

## 候选项目

- [rany2/edge-tts](https://github.com/rany2/edge-tts)（约 12.9k stars）：微软 Edge 在线神经语音，无需 API Key，输出 MP3。中文女声丰富（晓晓、晓伊、晓涵、晓梦、晓墨、晓秋、晓睿、晓双、晓萱、晓颜、晓悠、晓甄等），适合服务端调用后把音频返回给壁纸播放。**采用此方案。**
- [travisvn/openai-edge-tts](https://github.com/travisvn/openai-edge-tts)（约 2.2k stars）：把 Edge TTS 包装成 OpenAI 兼容接口，需要自建服务。
- [QwenAudio/CosyVoice](https://github.com/QwenAudio/CosyVoice)（约 24.8k stars）：多语言大模型语音生成与克隆，效果好但需要 GPU 部署，不适合壁纸实时调用。
- [bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS)（约 65k stars）：少样本声音克隆，同样需要本地/GPU 推理。
- sherpa-onnx / Piper：离线 TTS，可做安卓系统语音引擎（如 SherpaOnnxTtsEngineAndroid），装好后会出现在壁纸的系统音色列表里。

## 结论

壁纸新增「在线神经音色」：服务端按 edge-tts 协议合成 MP3 返回播放，失败时自动回退手机系统语音；原有系统音色与声线风格保留。
