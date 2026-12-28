# TimeTodo · 公共发布与在线更新通道

> 本仓库只用于 **发布版本**（APK / update.json / Release notes），不包含源码。源码归档在私人仓库 `Clown119/timetodo_v1_codo`。

## 当前最新版本

| 版本 | 标签 | APK | 大小 | SHA-256 |
|---|---|---|---|---|
| **1.1.0+2**（release 签名） | `v1.1.0` | [TimeTodo-1.1.0+2-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.1.0/TimeTodo-1.1.0+2-release.apk) | 13,174,277 B | `A8902094CE18145DC97242E7E09D80DB446F2D5310B18C74999A773472D82863` |
| 1.0.1+1（release 签名） | `v1.0.1` | [TimeTodo-1.0.1+1-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.0.1/TimeTodo-1.0.1+1-release.apk) | 13,174,277 B | `5A83293D5A10C30B863615C4075CDC8D540A10CA907D20ED87042938B1FB4483` |
| 1.0.0+0（release 签名，基线） | `v1.0.0` | [TimeTodo-1.0.0-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.0.0/TimeTodo-1.0.0-release.apk) | 13,174,277 B | `D2D582B8C997ED2198B72FF7F83889CF1BAB34F1C04365655278C88084FC73EC` |

- 最新发布页：https://github.com/Clown119/timetodo_v1/releases/tag/v1.1.0
- **签名**：release 签名（APK Signature Scheme v2），证书 DN `CN=TimeTodo, OU=Release, O=Clown119, L=Shanghai, ST=Shanghai, C=CN`，证书 SHA-256 `D7:EA:3B:F4:97:15:49:22:61:70:CC:FC:0C:B0:33:6A:B4:8D:EC:CF:B8:71:58:7C:C4:76:19:7F:83:40:15:39`。1.0.0 / 1.0.1 / 1.1.0 使用同一签名，可相互升级。
- 1.1.0+2 首个 B 增量：此刻页“复制今日清单”生成 Markdown 到剪贴板；其余 B 项（回收站/子任务/标签/批量等）未开始。
- 旧的 1.0.0 debug 签名基线需卸载一次后才能安装 release 签名包；此后升级沿用同一签名。release 构建不带 debug 演示种子，首次启动为空库。
- 已知边界：OEM/ColorOS 真机桌面角标实际显示未验证；旧 1.0.0 debug 安装需一次性卸载。

## 默认在线更新源

```text
https://raw.githubusercontent.com/Clown119/timetodo_v1/main/update.json
```

- App“我的 → 检查更新 → 更新源”预填此地址；留空恢复默认；可覆盖为其它 HTTPS update.json。
- 主清单失败时回退 `https://api.github.com/repos/Clown119/timetodo_v1/releases?per_page=100` → `/releases/latest`。
- 当前 manifest 为 `1.1.0` / versionCode 3；1.0.1 与 1.0.0 release 用户检查更新可发现 1.1.0 并升级。

## 发布新版本流程

1. 私人源码仓库用同一 release keystore 构建新版本（`assembleRelease`），记录 APK 大小、SHA-256、versionCode。
2. 创建 GitHub Release（如 `v1.2.0`）并上传 release APK asset。
3. 更新 main 分支 `update.json`（version/versionCode 递增、assets[0] 指向新 asset；更新 publishedAt、notesMarkdown、releaseUrl）。
4. 在旧 release-signed 版本上检查更新 → 发现新版本 → 下载 → SHA-256 校验 → 系统安装器更新 → 安装回执。
5. 验证 `/releases?per_page=100` 与 `/releases/latest` JSON 均可解析。

## update.json（当前）

```json
{
  "schema": 1,
  "version": "1.1.0",
  "versionCode": 3,
  "notesMarkdown": "TimeTodo 1.1.0+2 — 首个 B 增量（B8 子集：复制今日清单 Markdown）。\n\n- 新增：此刻页头部“复制今日清单”按钮；按当前日窗口、排除已归档分组、沿用 Today 排序生成 Markdown：标题、完成勾选、状态、开始时间、计划/实际时长、分组、地点、完成统计与生成署名；空日有友好提示。生成后写入剪贴板并 Snackbar 确认。\n- 帮助：把今天发给自己/同事/笔记应用，不新增网络、账号或权限。\n- 验证：JVM 292 tests / 0 failures / 16 suites（新增 DailyDigestTest 3 项）；connected 52 tests / 0 failures（含 34 条 Compose UI e2e，新增 TodayDigestUiTest）。\n- 兼容：保留 1.0.1+1 全部功能；无数据库 schema 变化；旧备份、旧设置与 1.0.1 升级路径保持。\n- 签名：release keystore（APK Signature Scheme v2），证书 DN `CN=TimeTodo, OU=Release, O=Clown119, L=Shanghai, ST=Shanghai, C=CN`，证书 SHA-256 `D7:EA:3B:F4:97:15:49:22:61:70:CC:FC:0C:B0:33:6A:B4:8D:EC:CF:B8:71:58:7C:C4:76:19:7F:83:40:15:39`。\n- 安装包：`TimeTodo-1.1.0+2-release.apk`，13,174,277 B；SHA-256：`a8902094ce18145dc97242e7e09d80db446f2d5310b18c74999a773472d82863`。\n- 升级：与 1.0.1 同一 release 签名；从 1.0.1+1 通过默认源可发现 1.1.0 并升级。旧 1.0.0 debug 包仍需先卸载一次。\n\n说明：回收站/子任务/标签/优先级/批量等 P1 B 项尚未开始；本版本仅交付 B8 的一个独立小增量（复制今日清单），不将其他 B 能力宣称为已有。",
  "releaseUrl": "https://github.com/Clown119/timetodo_v1/releases/tag/v1.1.0",
  "publishedAt": "2026-12-28T15:16:01Z",
  "assets": [
    {
      "name": "TimeTodo-1.1.0+2-release.apk",
      "url": "https://github.com/Clown119/timetodo_v1/releases/download/v1.1.0/TimeTodo-1.1.0+2-release.apk",
      "size": 13174277,
      "sha256": "a8902094ce18145dc97242e7e09d80db446f2d5310b18c74999a773472d82863"
    }
  ]
}
```

## 校验与复现

```powershell
(Get-FileHash .\TimeTodo-1.1.0+2-release.apk -Algorithm SHA256).Hash
# 期望（小写）
a8902094ce18145dc97242e7e09d80db446f2d5310b18c74999a773472d82863
```

2026-12-28 · TimeTodo 1.1.0+2 首个 B 增量。
