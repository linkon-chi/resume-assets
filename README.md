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

## 技能包下载

`campus-resume-cn`（中文校招简历技能，v5.2，63 KB）下载即用：

- GitHub 下载页：https://github.com/linkon-chi/resume-assets/blob/main/campus-resume-cn_v5.2_%E6%8A%80%E8%83%BD%E5%8C%85.zip
- jsDelivr 直链：https://cdn.jsdelivr.net/gh/linkon-chi/resume-assets@main/campus-resume-cn_v5.2_技能包.zip

解压后得到 `campus-resume-cn/` 文件夹，放进 `...\.doubao\agent_mode\workspace\.user_skills\` 或对应客户端的 skills 目录即可。依赖只有 `python-docx` 与 `pillow`。

能力：7 种版式 + 23 套模板参数、可选封面（大校徽 + 3:4 证件照）、给出具体单位与岗位后自动附一页自荐书、自动压一页、按校名自动配校徽。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `logos.json` | 索引：`logos`（校名 → 文件名）、`base_url`、`bundle`、`version` |
| `logos.zip` | 整包：`logos/<校名>.png`，长边 220px、96 色量化，平均 11 KB/张 |
| `campus-resume-cn_v5.2_技能包.zip` | 简历技能本体（SKILL.md + 渲染脚本 + 模板参数 + 校徽索引） |

## 换成自己的仓库

1. Fork 或新建**公开**仓库（公开才能白用 jsDelivr）；
2. 上传 `logos.zip` 与 `logos.json`（网页 Add file → Upload files，一次提交即可）；
3. 把 `logos.json` 的 `base_url` 改成 `https://cdn.jsdelivr.net/gh/<你的用户名>/<仓库名>@main/`；
4. 在技能 `assets/logos/remote.json` 填新的 `index_url`，或运行时 `--logo-index` 指定。

坑位：URL 里的 `@main` 不能被百分号转义（会返回 400）；网页上传二进制大文件偶发 "Something went really wrong"，单独重传一次通常就好。jsDelivr 有缓存，更新素材后可用 `?v=2` 强刷。

## 生成方式

原始素材为公开校徽合集，用 Pillow 统一处理：长边 220px、96 色量化，单张 276 KB → 约 11 KB（整包 372 MB → 15 MB）。

## 版权

校徽为各高校标识，仅用于学生简历等正当用途；本仓库为个人整理分发，如权利人要求可随时删除。
