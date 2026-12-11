<!-- source: https://mkvtoolnix.download/doc/mkvmerge.html -->

# mkvmerge / mkvtoolnix 参考

## 核心命令

```bash
mkvmerge -o output.mkv \
  --language 0:ja --track-name "0:Main Audio" input.mkv \
  --language 0:zh-Hans --track-name "0:Simplified Chinese" subs.SC.ass \
  --attachment-mime-type application/x-truetype-font --attach-file font.ttf
```

## 常用参数

| 参数 | 说明 |
|------|------|
| `-o <file>` | 输出文件 |
| `--language <tid>:<code>` | 设置轨道语言 (BCP 47) |
| `--track-name "<tid>:<name>"` | 设置轨道显示名称 |
| `--attachment-mime-type <mime>` | 附件 MIME 类型 |
| `--attach-file <file>` | 附加文件到容器 |
| `--default-track <tid>:<bool>` | 设置默认轨道 |
| `--forced-track <tid>:<bool>` | 强制轨道标记 |

## 字体 MIME 类型

| 扩展名 | MIME |
|--------|------|
| `.ttf` | `application/x-truetype-font` |
| `.otf` | `application/vnd.ms-opentype` |
| `.ttc` | `application/x-truetype-collection` |

## 验证输出

```bash
mkvinfo output.mkv                          # 完整信息
mkvinfo -s -a output.mkv                    # 只看轨道和附件
mkvinfo -s -a output.mkv | grep -E "Track|Language|Font"  # 关键字段
```
