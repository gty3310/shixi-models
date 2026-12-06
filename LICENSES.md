# 许可证清单（审计记录）

本仓是 Gitee 私有仓 `shixi-models` 的公开镜像。纳入镜像的每个模型都逐项核实过
上游来源与许可证，确认允许公开再分发后才镜像；许可证全文存放在 `licenses/`
目录。审计日期：2026-12-06。

| 模型（目录） | 上游 | 许可证 | 可否公开再分发 |
|---|---|---|---|
| sherpa-onnx 流式 Zipformer 中文 14M int8（`asr-zh-14m/`） | HuggingFace `csukuangfj/sherpa-onnx-streaming-zipformer-zh-14M-2023-02-23` | Apache-2.0（上游模型卡 `license: apache-2.0`） | ✅ 可 |
| Kokoro 多语种 TTS int8 v1.1（`kokoro/`） | `hexgrad/Kokoro-82M-v1.1-zh`，经 sherpa-onnx 打包为 `kokoro-int8-multi-lang-v1_1` | Apache-2.0（上游模型卡 `license: apache-2.0`） | ✅ 可 |
| └ 其中 `espeak-ng-data.zip`（分片存放） | espeak-ng 项目 | GPL-3.0 | ✅ 可（copyleft：须随附 GPL 全文与来源；源码见 https://github.com/espeak-ng/espeak-ng ） |
| SenseVoiceSmall int8（`sensevoice/`） | `FunAudioLLM/SenseVoiceSmall`（阿里巴巴），经 sherpa-onnx 导出 ONNX | FunASR 模型开源协议 v1.1 | ✅ 可（§2.1 允许使用、复制、修改和分享；§2.2 要求注明出处与作者、保留模型名称——本仓已照办） |

许可证全文：

- `licenses/Apache-2.0.txt` — 适用于 `asr-zh-14m/` 与 `kokoro/`（espeak-ng-data 除外）
- `licenses/GPL-3.0.txt` — 适用于 `kokoro/espeak-ng-data.zip`
- `licenses/FunASR-Model-License.txt` — 适用于 `sensevoice/`；SenseVoice 与 FunASR
  名称归阿里巴巴集团所有，本仓仅按其协议镜像分发

## 未纳入镜像的内容（重要）

Gitee 源仓的 `tts-packs/` 目录（注释念读音频包，共 6 包）**未镜像到本仓**，原因：

- 《论语》白话导读（lunyu-daodu）与《大学》耕夫注（daxue-gengfu）是当代作者的
  著作，公开再分发授权未取得；
- 其余各包（直解、集注）虽为古籍文本，但音频由语音合成服务生成，生成音频的
  公开再分发权属无书面依据；
- 项目红线：音频只放私有仓库、不公开传播。

这些文件仍只在 Gitee 私有仓 `shixi-models` 内提供。
