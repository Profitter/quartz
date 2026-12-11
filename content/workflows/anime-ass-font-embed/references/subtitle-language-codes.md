<!-- compiled from anime-ass-font-embed skill -->

# 字幕语言码映射表

## Fansub 后缀 → BCP 47

| 后缀 | BCP 47 | 轨道名 | 双语? |
|------|--------|--------|:-----:|
| `.JPSC.ass` | `zh-Hans` | Simplified Chinese and Japanese | ✅ |
| `.JPTC.ass` | `zh-Hant` | Traditional Chinese and Japanese | ✅ |
| `.CHS.ass` / `.SC.ass` / `.GB.ass` | `zh-Hans` | Simplified Chinese | ❌ |
| `.CHT.ass` / `.TC.ass` / `.BIG5.ass` | `zh-Hant` | Traditional Chinese | ❌ |
| `.ENG.ass` | `en` | English | ❌ |
| `.JPN.ass` | `ja` | Japanese | ❌ |

## BCP 47 标签

| 代码 | 含义 |
|------|------|
| `zh-Hans` | 中文简体 |
| `zh-Hant` | 中文繁体 |
| `en` | 英语 |
| `ja` | 日语 |

## 关键事实

- **BIG5** = 大五码，繁体 → `zh-Hant`
- **GB** = 国标，简体 → `zh-Hans`
- **JPSC/JPTC** = 中日双语（日语音轨 + 中文字幕）
- 播放器读取的是 IETF BCP 47 标签，不是旧 ISO 639-2/B 码
