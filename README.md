# resume-assets · 中文校招简历素材库

给「campus-resume-cn」技能用的公开素材仓库：**1376 所高校透明底校徽**，通过 jsDelivr 免费 CDN 全球可达，无需对象存储、无需 API Key。

## 直接用

```
索引：https://cdn.jsdelivr.net/gh/linkon-chi/resume-assets@main/logos.json
整包：https://cdn.jsdelivr.net/gh/linkon-chi/resume-assets@main/logos.zip
```

```bash
# 技能里只写校名，脚本自动拉取并缓存
python scripts/build_resume_docx.py --input resume.json --output 张三_数据分析_浙江大学.docx --school "浙江大学"
```

首次使用下载一次整包（约 15 MB，1376 张 PNG），解压到本地缓存后完全离线；索引缓存 24 小时。下载会在 jsDelivr / GitHub raw / gcore、fastly 之间自动回退。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `logos.json` | 索引：`logos`（校名 → 文件名）、`base_url`、`bundle`、`version` |
| `logos.zip` | 整包：`logos/<校名>.png`，长边 220px、96 色量化，平均 11 KB/张 |

## 换成自己的仓库

1. Fork 或新建**公开**仓库（公开才能白用 jsDelivr）；
2. 上传 `logos.zip` 与 `logos.json`（网页 Add file → Upload files，一次提交即可）；
3. 把 `logos.json` 的 `base_url` 改成 `https://cdn.jsdelivr.net/gh/<你的用户名>/<仓库名>@main/`；
4. 在技能 `assets/logos/remote.json` 填新的 `index_url`，或运行时 `--logo-index` 指定。

> 坑位：URL 里的 `@main` 不能被百分号转义（会返回 400）；网页上传二进制大文件偶发 "Something went really wrong"，单独重传一次通常就好。jsDelivr 有缓存，更新素材后可用 `?v=2` 强刷。

## 生成方式

原始素材为公开校徽合集，用 Pillow 统一处理：长边 220px、96 色量化，单张 276 KB → 约 11 KB（整包 372 MB → 15 MB）。

## 版权

校徽为各高校标识，仅用于学生简历等正当用途；本仓库为个人整理分发，如权利人要求可随时删除。