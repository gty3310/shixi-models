# shixi-models（GitHub 公开镜像）

「弦歌 / 时习 Shixi」App 端侧语音模型的 **GitHub 公开镜像**，供海外用户下载。
主仓在 Gitee 私有仓 `gty3310/shixi-models`；本仓内容与主仓逐字节一致
（镜像时逐文件核对大小与 md5）。

> 注意：App 目前仍从 Gitee 取模型，本镜像先行供海外下载与后续双源改造使用。

## 内容与取文件方式

全部文件按与主仓相同的相对路径直接存放在本仓中，按路径取文件即可。
较大的文件在源仓即以 2 MiB 分片存放（文件名后缀 `.partNNN`）：按序号下载
全部分片、依次拼接成整件，再按 `model-manifest.json` 记录的整件大小与 md5
校验，即得原始模型文件。

| 目录 | 模型 | 整件大小（拼接后） | 仓内文件数 |
|---|---|---|---|
| `asr-zh-14m/` | sherpa-onnx 流式 Zipformer 中文 14M（int8）ASR | encoder 21,621,684 B；decoder、joiner、tokens.txt 为整文件 | 14 |
| `kokoro/` | Kokoro 多语种 TTS int8 v1.1（中英） | model.int8.onnx 114,299,010 B；voices.bin 53,790,720 B；其余词典/数据文件见目录 | 98 |
| `sensevoice/` | SenseVoiceSmall（int8）ASR | model.int8.onnx 239,233,841 B；tokens.txt 为整文件 | 116 |
| `model-manifest.json` | 机器可读清单（各文件与分片的大小、md5、拼接校验值） | — | 1 |

本仓所有单个文件均小于 100 MB（分片为 2 MiB），无文件需要走 Release 附件。

## 许可证

各模型的上游、许可证与审计结论见 [LICENSES.md](LICENSES.md)，许可证全文在
`licenses/` 目录。简述：

- `asr-zh-14m/`、`kokoro/` — Apache-2.0（其中 `kokoro/espeak-ng-data.zip`
  为 GPL-3.0）
- `sensevoice/` — FunASR 模型开源协议 v1.1（阿里巴巴；允许分享，须注明出处）

源仓 `tts-packs/`（注释念读音频包）因授权未明**不在本镜像内**，详见
LICENSES.md 的说明。

---

## 附录：源仓 README 原文（ASR 模型说明）

# 时习识读模型文件

这是「时习 Shixi」识读模式用的端侧语音识别模型的源文件，现存放在
Gitee 私有仓 **shixi-models**；本地 `~/workspace/shixi-models-staging`
是同一份源文件的暂存镜像。

## 模型

- sherpa-onnx 流式 Zipformer 中文 14M（int8 量化）
- 上游：HuggingFace `csukuangfj/sherpa-onnx-streaming-zipformer-zh-14M-2023-02-23`
- 用途：用户领读经典时 App 在旁听、按去声调拼音比对纠错，录音不出手机

## 内容

目录 `asr-zh-14m/` 下四件（合计 25,354,625 字节，约 25.4MB）：

| 文件 | 大小（字节） | md5 |
|---|---|---|
| encoder-epoch-99-avg-1.int8.onnx | 21,621,684 | c9ecbe3dfb3e621fd9456c25bf27c567 |
| decoder-epoch-99-avg-1.int8.onnx | 1,888,682 | 2e9d02477ff9ed962947ffee2b8415e0 |
| joiner-epoch-99-avg-1.int8.onnx | 1,795,562 | bdd63b53f8da4f1da03cc13a0af567c1 |
| tokens.txt | 48,697 | 4c13b185ca1b5ab7df238a95cc891785 |

四件的 size 与 md5 已与 App 内 `AsrModelStore` 的期望清单逐一核对一致。
机器可读清单见同目录 `model-manifest.json`。

## encoder 的存放方式

encoder 整件 21,621,684 字节，单请求整传与发行版附件上传均实测被通道
断开，故在仓内拆为 11 片存放：`encoder-epoch-99-avg-1.int8.onnx.part00`
至 `part10`（每片 2,097,152 字节、末片 650,164 字节）。按序号顺序拼接
即为原文件；整件与各片的 size/md5 见 `model-manifest.json` 的
`delivery` 字段。其余三件（decoder、joiner、tokens.txt）为整文件存放。

## App 侧取用

decoder、joiner、tokens.txt 经 contents API 整文件下载；encoder 按
`model-manifest.json` 的 `delivery.parts` 顺序逐片下载后拼接，并以
整件 md5 校验。
