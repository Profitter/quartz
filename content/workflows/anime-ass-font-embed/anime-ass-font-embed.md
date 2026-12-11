---
title: 动漫 ASS 字体嵌入 Workflow
created: 2026-06-03
published: 2026-06-03
modified: 2026-12-11
updated: 2026-12-11
type: workflow
tags: [anime, mkv, ass, subtitles, fonts, mkvtoolnix, tmdb, workflow]
sources: []
---

# 动漫 ASS 字体嵌入 Workflow

将番剧原始 MKV、外部 ASS 字幕与 font（字体）包封装为自带 attachment（字体附件）的单文件 MKV，消除换设备或更换播放器后的 font 缺失、样式回退及字幕组指定 font 缺失的问题。

## 运行环境（2026-12-11 实测）

| 项 | 值 |
| --- | --- |
| 执行机 | CT 555（`<LAN>.5`），Docker LXC |
| SMB 根 | `/mnt/smb/Anime/` |
| mkvmerge | v92.0（"Everglow"），64-bit |
| 核心脚本 | `/usr/local/bin/embed-fonts`（约 19 KB） |
| 清理脚本 | `/usr/local/bin/cleanup-anime`（约 6 KB） |
| 依赖 | `7z`、`jq`、`curl`、`python3`（均可用） |
| TMDB API Key | 已配置，公开文档统一写 `<REDACTED>` |

这套流程在执行机上通过 mkvmerge v92 与 `/usr/local/bin/embed-fonts`、`/usr/local/bin/cleanup-anime` 两个脚本完成封装和清理，所有脚本调用均围绕 `/mnt/smb/Anime/` 下的 SMB 共享目录展开。其中 `7z` 负责解压 font 压缩包，`curl` 负责发起 TMDB 查询请求，`python3` 用于删除带方括号的 `[Fonts]` 目录；公开记录中执行机地址与 API Key 分别脱敏为 `<LAN>.5` 与 `<REDACTED>`。

## 七阶段流程

0. **Pre-Organization（手动）**：解压字幕与 font 压缩包，使根目录只保留正片 MKV、ASS 字幕及 font 包/font 文件夹；将 NCED、NCOP、PV、CM、SP、Teaser、Scans 移至 `backdrops/`，将 CD、OST 移至 `theme-music/`；删除 Menu/IV/Web/WebPreview/embedded/bat。后续扫描直接以根目录文件为对象，人工整理必须在脚本介入前完成。完成标志是根目录仅剩正片、ASS 与 font 资源且压缩包均已解压；若未提前归类，无关文件会干扰流程；若遗漏解压，所需字幕与 font 则无法进入后续步骤。
1. **Backup**：脚本在执行任何修改前，先将匹配 `[Group]*.mkv`、`[Group]*.ass`、`[Group]*.7z` 的文件复制到 `.backup/raw/`；备份必须置顶执行，以确保后续重命名与封装前保留完整原件，且由于重复运行会跳过已备份文件，中断后可安全重跑。通过标准为 `.backup/raw/` 已收录全部原始 MKV、ASS 与 font 包；若漏掉无 `[Group]*` 前缀的 `*Fonts*.7z`，出错时将缺少原始 font 包用于回退。
2. **TMDB Lookup**：剥离组名与技术标签后调用 TMDB 查询英文剧名，并识别季号（`2nd Season` / `Season 2` → `S02`）与分辨率（`[Ma10p_1080p]` → `1080p`）；此阶段必须在重命名之前完成，才能为后续规范文件名提供所需的剧名、季号与分辨率标签。验收看查回的英文剧名、季度及分辨率是否符合实际番剧；组名、技术标签或全角字符未剥离干净会导致 TMDB 查不到剧集或匹配错误，直接影响后续 Rename 与最终成品命名。
3. **Rename**：在取得 TMDB 结果后立即将 MKV 与 font 包重命名为 `Show.Name.S02E25.mkv` 和 `Show.Name.Fonts.7z`，使多集输入格式对齐；而刻意保留 ASS 原名，是为了留存 `.JPSC.ass` 等语言后缀供阶段 5 判别语言。完成标志是 MKV 与 font 包已转为规范名、ASS 文件名未发生变化；若误改 ASS 名称或丢弃后缀，后续将无法正确映射字幕语言与 track（轨道）名称。
4. **Font Extraction**：将 font 包中的 `.ttf`、`.otf`、`.ttc` 解压至 `/tmp/anime-font-embed/`，并扁平化处理 `[Fonts]/` 子目录；必须在封装前把散落或嵌套的 font 集中到临时目录，才能统一处理文件名问题并交给 `mkvmerge`。通过标准为 `/tmp/anime-font-embed/` 中已汇集全部扁平化后的 `.ttf`、`.otf`、`.ttc` 文件；跳过扁平化会漏掉子目录中的 font，特殊字符 font 名的安全名处理则在阶段 5 交给 `mkvmerge` 前进行。
5. **Mux**：前序规范化文件与安全名 font 就绪后，再通过 `mkvmerge` 合并视频、ASS 字幕与 font 执行 mux（混流封装），一次性输出 `Show.Name - S02E25 - 1080p.mkv`。脚本对输入 MKV 的第 1 条 track 写入 `--language 0:ja --track-name "0:Main Audio"`（当前脚本约定；片源 track 顺序不同时需先确认），字幕 track 使用 BCP 47 语言码 `zh-Hans` / `zh-Hant` 与英文 track 名；因为将 font 写为内部 attachment 而非依赖外挂目录，单文件 MKV 在换设备或更换播放器后仍自带所需 font。验收看输入 MKV 第 1 条 track、字幕语言码、英文 track 名及 font attachment 是否均符合映射规范；缺失 attachment 或语言码有误会导致播放器端出现样式回退、font 缺失或无法识别语言。
6. **Final Cleanup（交互确认）**：全部集数验证可播放后，运行 `cleanup-anime` 并经交互确认，删除 `.backup/`、`[Fonts]/`、font 压缩包、残留 ASS 与中间 MKV；保留 `backdrops/`、`theme-music/` 与最终成品。清理放在最后：一旦删除备份、ASS 与 font 资源，单集便无法重新封装。以全集均已通过 `mkvinfo` 检查与播放器实测为准；若在验证完成前提前运行清理，发现单集异常时将无法恢复原始素材。

## 阶段与产物对照

| 阶段 | 输入 | 产物 | 失败后的可观察现象 |
| --- | --- | --- | --- |
| 0. Pre-Organization | 原始根目录（正片、字幕/font 压缩包、特典及杂项） | 根目录正片 MKV、ASS、`[Group] [Fonts].7z`、`[Fonts]/`、`backdrops/`、`theme-music/` | ASS 未解压或未留在根目录，后续找不到 ASS |
| 1. Backup | 匹配 `[Group]*.mkv`、`[Group]*.ass`、`[Group]*.7z` 的文件 | `.backup/raw/` 中的原始文件备份 | 无组名前缀的 `*Fonts*.7z` 备份遗漏 |
| 2. TMDB Lookup | 剥离组名、技术标签与非 ASCII 字符后的剧名线索 | 英文剧名、季号（如 `S02`）、分辨率（如 `1080p`） | 全角字符与组名干扰导致 TMDB 查不到剧集 |
| 3. Rename | 原始 MKV、font 包、ASS 与 TMDB 结果 | `Show.Name.S02E25.mkv`、`Show.Name.Fonts.7z`（ASS 保持原名） | CIFS 下 `mv` 报 Device busy；ASS 后缀被误改导致语言识别失败 |
| 4. Font Extraction | `Show.Name.Fonts.7z` 与 `[Fonts]/` 目录 | `/tmp/anime-font-embed/` 下扁平化的 `.ttf`/`.otf`/`.ttc` | `[Fonts]/` 子目录未扁平化导致 font 漏掉 |
| 5. Mux | `Show.Name.S02E25.mkv`、原名 ASS、`/tmp/anime-font-embed/` 中的 font | `Show.Name - S02E25 - 1080p.mkv`（含 track 元数据与 font attachment） | MKV 与 ASS 不同组导致找不到 ASS；font 名 sanitize 为空导致未嵌入 |
| 6. Final Cleanup | 已完成全集验证的剧集目录 | 仅保留 `backdrops/`、`theme-music/` 与最终成品 MKV | CIFS 下对 `[Fonts]` 执行 `rm -rf` 静默失败 |

## 标准目录

```
Anime Title/
├── [Group] Title [01].mkv          ← 正片
├── [Group] Title [01].JPSC.ass     ← 简中日双语字幕
├── [Group] Title [01].JPTC.ass     ← 繁中日双语字幕
├── [Group] [Fonts].7z              ← font 包（保留）
├── [Fonts]/                        ← 解压后的 font（保留）
├── backdrops/                      ← NCED/NCOP/PV/CM/SP/Teaser/Scans
└── theme-music/                    ← CD/OST
```

## 字幕后缀与语言映射

| ASS 后缀 | BCP 47 语言码 | Track 名称 |
| --- | --- | --- |
| `.JPSC.ass` | `zh-Hans` | Simplified Chinese and Japanese |
| `.SC.ass` / `.CHS.ass` / `.GB.ass` | `zh-Hans` | Simplified Chinese |
| `.JPTC.ass` | `zh-Hant` | Traditional Chinese and Japanese |
| `.TC.ass` / `.CHT.ass` / `.BIG5.ass` | `zh-Hant` | Traditional Chinese |
| `.ENG.ass` | `en` | English |
| `.JPN.ass` | `ja` | Japanese |

## 常用命令

```bash
# 通过 SSH 在执行机处理单集
ssh root@<LAN>.5 "embed-fonts '/mnt/smb/Anime/Anime Title' 25"

# 只测字幕、不嵌 font、不删中间文件
NOT_FONT=1 NOT_DEL=1 embed-fonts "/mnt/smb/Anime/Anime Title" 01

# 验证输出 track 与 attachment
mkvinfo -s -a "Show.Name - S02E25 - 1080p.mkv" | grep -E "Track|Language|Font"

# 全部集数验证后清理
cleanup-anime "/mnt/smb/Anime/Anime Title"
```

## 执行节奏与单集验证

经 SMB 处理 1.2 GB 文件约耗时 15 秒，单集开销明显，因此应先单集验证、再按集推进，避免未验证就批量跑全部集数。处理新番剧时先用 `NOT_FONT=1 NOT_DEL=1` 试跑第一集：两个开关会跳过 font 嵌入并保留中间文件，便于先确认脚本能否正确识别 ASS 字幕，以及 BCP 47 语言码和英文 track 名称是否准确；确认无误后再去掉开关执行完整嵌 font 流程。每次验证或调参重跑时无需手动清理 `.backup/raw/`，因为 Backup 阶段会自动跳过已备份文件，直接重跑即可保留原始素材并更新后续产物。

## 常见坑

1. **08/09 集号崩**：bash 默认把带前导零的 `08`、`09` 当作八进制处理并报错；脚本内使用 `$((10#$ep))` 显式指定基数 `10#` 强制按十进制解析，消除前导零引发的八进制错误。
2. **SMB `mv` 报 Device busy**：由 CIFS 文件锁引起；文件移动改为先用 `cp -n` 复制，再用 `rm -f` 删除原文件，拆分为两步绕开 CIFS 文件锁导致的移动冲突。
3. **`[Fonts]` 删不掉**：在 CIFS 下对包含方括号的路径执行 `rm -rf` 会静默失败；改用 `python3` 的 `shutil.rmtree()` 删除，避免方括号路径静默失败并彻底移除 `[Fonts]/`。
4. **Font 嵌入失败**：含中文或特殊字符的 font 文件名在 sanitize 后会变为空名或仅剩 `.TTF`；脚本先将其复制为纯 ASCII 编号的 `font_N.ext` 安全名再嵌入，防止被 sanitize 清空并确保 `mkvmerge` 正常读写。
5. **Font 包备份前缀遗漏**：Backup 阶段仅备份 `[Group]*` 前缀文件；无组名前缀的 `*Fonts*.7z` 需手动补备份，例如：`find /mnt/smb/Anime/Anime\ Title -maxdepth 2 \( -name '*Fonts*.7z' -o -name '*Fonts*.zip' \) -exec cp {} .backup/raw/ \;`。
6. **找不到 ASS 字幕**：当 MKV 与 ASS 来自不同字幕组且 basename 对不上时，需显式传入集号，例如 `embed-fonts "/mnt/smb/Anime/Anime Title" 01`，让脚本绕开 basename 对齐限制直接按集匹配 ASS。
7. **TMDB 查不到剧集**：全角字符与组名会干扰检索；查询前需 strip 非 ASCII 字符，并用 `curl -G --data-urlencode` 对参数编码传参（API Key 统一记为 `<REDACTED>`），避免干扰字符导致 TMDB 检索失败。
8. **SMB 速度慢与防误删**：经 SMB 处理 1.2 GB 文件约耗时 15 秒，避免一次性批量跑全部集数；全集验证完成前绝对不删 `.ass`/`.ssa`/`.srt`、`[Fonts]/` 与 `*Fonts*.7z`（本流程的自动语言映射只覆盖 ASS；`.ssa`/`.srt` 不在映射内，但同样不要提前删除），`cleanup-anime` 留到最后执行，保留原始字幕与 font 资源才能支撑任意单集重跑。

## 验证清单

- [ ] `.backup/raw/` 中包含原始 MKV、ASS 与 font 包：核对正片、字幕及无组名前缀 `*Fonts*.7z` 均已备份，防止遗漏后无法回退。
- [ ] TMDB 英文剧名与季号正确：比对返回的英文剧名及 `S02` 等季号是否符合实际番剧，排查全角字符或组名干扰引发的错配。
- [ ] 输出文件名为 `Show.Name - S02E25 - 1080p.mkv`：检查最终文件名中的剧名、季集号与分辨率完整无误，排除集号解析失败或标签提取异常。
- [ ] 输入 MKV 第 1 条 track 为 `ja` / `Main Audio`：检查输出 MKV 的第 1 条 track 与语言标记是否符合脚本设定，确认封装时 track 参数已正确写入。
- [ ] 字幕 track 的 BCP 47 语言码与英文 track 名称正确：核对简繁及日英后缀已准确映射为 `zh-Hans`/`zh-Hant` 与对应英文 track 名，避免双语与纯中文名称错配或语言码错误。
- [ ] 完成 `mkvinfo` 检查且可见 font attachment：确认 `mkvinfo` 输出中存在 `Font` 项，排查 font 名 sanitize 为空或解压漏项导致的未嵌入。
- [ ] 播放器实测字幕样式正常：抽检实际播放画面中的 font 渲染与排版表现，确认特定播放器下未出现 font 缺失或样式回退。
- [ ] 全部集数完成后才执行 `cleanup-anime`：全集通过上述各项校验后再交互确认清理，避免提前删除原始字幕、font 包与备份导致单集异常无法修复。
