1|---
2|title: 动漫 ASS 字体嵌入 Workflow
3|created: 2026-06-03
4|updated: 2026-06-03
5|type: concept
6|tags: [anime, mkv, ass, subtitles, fonts, mkvtoolnix, tmdb, workflow]
7|sources: []
8|---
9|
10|# 动漫 ASS 字体嵌入 Workflow
11|
12|> 把原始番剧 MKV + 外部 ASS 字幕 + 字体包，封装成自带字体的单文件。
13|> 在 CT 555（<LAN>.5）上运行，由枫通过 SSH 调度。
14|
15|## 一句话
16|
17|```
18|下载 → 解压 → 整理目录 → embed-fonts → 验证 → cleanup
19|```
20|
21|## 环境
22|
23|| 项 | 值 |
24||----|-----|
25|| 执行机 | CT 555 (<LAN>.5) |
26|| SMB 路径 | `/mnt/smb/Anime/` |
27|| 核心工具 | `mkvmerge` v92, `/usr/local/bin/embed-fonts` |
28|| TMDB Key | `<REDACTED>` |
29|
30|## Phase 0: 前置整理（手动）
31|
32|下载完成后，把文件夹整理成标准结构：
33|
34|```
35|📂 [Group] Anime Title [规格]/
36|├── [Group] Title [01].mkv       ← 正片
37|├── [Group] Title [01].JPSC.ass  ← 简中日双语字幕
38|├── [Group] Title [01].JPTC.ass  ← 繁中日双语字幕
39|├── [Group] [Fonts].7z           ← 字体包（保留！）
40|├── [Fonts]/                     ← 解压后的字体（保留！）
41|├── backdrops/                   ← NCED/NCOP/PV/CM 等
42|│   └── Scans/
43|└── theme-music/                 ← CD/OST
44|```
45|
46|### 操作清单
47|
48|| 操作 | 对象 | 目标 |
49||:----:|------|:----:|
50|| ✅ 保留 | 正片 MKV + ASS 字幕 + 字体包/文件夹 | 根目录 |
51|| ➡️ 移走 | NCED/NCOP/PV/CM/SP/Teaser | `backdrops/` |
52|| ➡️ 移走 | CD/OST | `theme-music/` |
53|| 🗑️ 删除 | Menu/IV/Web/WebPreview/embedded/bat | 垃圾桶 |
54|
55|⚠️ **绝对不删**：`.ass` / `.ssa` / `.srt` 字幕文件、`[Fonts]/` 文件夹、`*Fonts*.7z` 字体包
56|
57|### 字幕文件重命名
58|
59|如果 ASS 后缀不规范，统一改：
60|
61|```bash
62|# JPSC → SC, JPTC → TC
63|for f in *\[JPSC\].ass; do mv -n "$f" "${f%\[JPSC\].ass}.SC.ass"; done
64|for f in *\[JPTC\].ass; do mv -n "$f" "${f%\[JPTC\].ass}.TC.ass"; done
65|```
66|
67|## Phase 1-5: 一键处理
68|
69|```bash
70|ssh root@<LAN>.5 "embed-fonts '/mnt/smb/Anime/Kusuriya no Hitorigoto 2nd Season' 25"
71|```
72|
73|脚本自动完成：
74|1. **Backup** → `.backup/raw/` 备份原始文件
75|2. **TMDB 查名** → 获取英文剧名 + 季号 + 分辨率
76|3. **重命名** → MKV 改为 `Show.Name.S02E25.mkv`（ASS 不重命名）
77|4. **提取字体** → `.ttf/.otf/.ttc` 解压到 `/tmp/anime-font-embed/`
78|5. **封装(mux)** → `mkvmerge` 合并视频 + 字幕 + 字体
79|
80|输出文件：
81|```
82|The.Apothecary.Diaries - S02E25 - 1080p.mkv
83|├── Video: ja / Main Audio
84|├── Sub: zh-Hans "Simplified Chinese and Japanese"
85|├── Sub: zh-Hant "Traditional Chinese and Japanese"
86|└── Fonts: N attachments
87|```
88|
89|成功后自动清理中间文件。原始文件在 `.backup/raw/` 保留。
90|
91|## Phase 6: 最终清理
92|
93|全部集数处理完毕并验证可播放后：
94|
95|```bash
96|ssh root@<LAN>.5 "cleanup-anime '/mnt/smb/Anime/Kusuriya no Hitorigoto 2nd Season'"
97|```
98|
99|清理后目录只剩：
100|```
101|📂 Anime Title/
102|├── Title - S01E01 - 1080p.mkv   ← 最终成品
103|├── Title - S01E02 - 1080p.mkv
104|├── ...（全部集数）
105|├── backdrops/
106|└── theme-music/
107|```
108|
109|## 调试
110|
111|```bash
112|# 先测字幕不嵌字体
113|NOT_DEL=1 NOT_FONT=1 embed-fonts "/mnt/smb/Anime/Show" 01
114|
115|# 加字体
116|NOT_DEL=1 embed-fonts "/mnt/smb/Anime/Show" 01
117|
118|# 检查输出
119|mkvinfo -s -a "Output - S01E01 - 1080p.mkv" | grep -E "Track|Language|Font"
120|```
121|
122|测试失败后，从 backup 恢复：
123|```bash
124|cp "$ANIME/.backup/raw/"*.mkv "$ANIME/"
125|cp "$ANIME/.backup/raw/"*01*.ass "$ANIME/"
126|```
127|
128|## 语言后缀映射
129|
130|| ASS 后缀 | 语言码 | 轨道名 |
131||----------|--------|--------|
132|| `.JPSC.ass` / `.SC.ass` / `.CHS.ass` / `.GB.ass` | `zh-Hans` | Simplified Chinese and Japanese |
133|| `.JPTC.ass` / `.TC.ass` / `.CHT.ass` / `.BIG5.ass` | `zh-Hant` | Traditional Chinese and Japanese |
134|| `.ENG.ass` | `en` | English |
135|| `.JPN.ass` | `ja` | Japanese |
136|
137|## 常见坑（按频率排序）
138|
139|| # | 症状 | 原因 | 解法 |
140||---|------|------|------|
141|| 1 | 08/09 集号崩溃 | bash 八进制陷阱 | `$((10#$ep))` 强制十进制 |
142|| 2 | `mv` 报 Device busy | SMB/CIFS 文件锁 | `cp -n` + `rm -f` 代替 |
143|| 3 | `[Fonts]` 删不掉 | CIFS 不支持方括号路径 | `python3 -c "import shutil; shutil.rmtree(...)"` |
144|| 4 | 找不到 ASS 字幕 | MKV 和 ASS 来自不同组 | `embed-fonts "Anime" 01` 指定集号 |
145|| 5 | 字体包没被备份 | 非 `[Group]` 前缀的文件名 | 手动 `find -name '*Fonts*' -exec cp {} .backup/raw/ \;` |
146|| 6 | 字体嵌入失败 | 中文字体名 → 空文件名 `.TTF` | 脚本已修：复制到 `font_N.ext` 安全名 |
147|| 7 | TMDB 查不到 | 全角字符干扰 | 查询前 strip 非 ASCII 字符 |

## 参考文档

- [mkvmerge 命令参考](references/mkvmerge-reference.md)
- [字幕语言码映射](references/subtitle-language-codes.md)
148|