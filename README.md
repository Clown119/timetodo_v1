# TimeTodo · 公共发布与在线更新通道

> 本仓库只用于 **发布版本**（APK / update.json / Release notes），不包含源码。源码归档在私人仓库 `Clown119/timetodo_v1_codo`。

## 当前最新版本

| 版本 | 标签 | APK | 大小 | SHA-256 |
|---|---|---|---|---|
| **1.2.0+3**（release 签名） | `v1.2.0` | [TimeTodo-1.2.0+3-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.2.0/TimeTodo-1.2.0+3-release.apk) | 13,174,281 B | `FC34B0CF5DE5C525EC5A73717657AE9523B53B7B6179761C1443A1710C463631` |
| 1.1.0+2（release 签名） | `v1.1.0` | [TimeTodo-1.1.0+2-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.1.0/TimeTodo-1.1.0+2-release.apk) | 13,174,277 B | `A8902094CE18145DC97242E7E09D80DB446F2D5310B18C74999A773472D82863` |
| 1.0.1+1（release 签名） | `v1.0.1` | [TimeTodo-1.0.1+1-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.0.1/TimeTodo-1.0.1+1-release.apk) | 13,174,277 B | `5A83293D5A10C30B863615C4075CDC8D540A10CA907D20ED87042938B1FB4483` |
| 1.0.0+0（release 签名，基线） | `v1.0.0` | [TimeTodo-1.0.0-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.0.0/TimeTodo-1.0.0-release.apk) | 13,174,277 B | `D2D582B8C997ED2198B72FF7F83889CF1BAB34F1C04365655278C88084FC73EC` |

- 最新发布页：https://github.com/Clown119/timetodo_v1/releases/tag/v1.2.0
- **签名**：release 签名（APK Signature Scheme v2），证书 DN `CN=TimeTodo, OU=Release, O=Clown119, L=Shanghai, ST=Shanghai, C=CN`，证书 SHA-256 `D7:EA:3B:F4:97:15:49:22:61:70:CC:FC:0C:B0:33:6A:B4:8D:EC:CF:B8:71:58:7C:C4:76:19:7F:83:40:15:39`。1.0.0 / 1.0.1 / 1.1.0 / 1.2.0 同一签名，可相互升级。
- 1.2.0+3 为 B4 子集：任务详情只读“计时记录”（每次开始/结束、暂停片段、时长与状态）；1.1.0 为 B8 子集“复制今日清单 Markdown”；其余 B 项未开始。
- 旧的 1.0.0 debug 签名基线需卸载一次后才能安装 release 签名包；此后升级沿用同一签名。release 构建不带 debug 演示种子，首次启动为空库。
- 已知边界：OEM/ColorOS 真机桌面角标实际显示未验证；旧 1.0.0 debug 安装需一次性卸载。

## 默认在线更新源

```text
https://raw.githubusercontent.com/Clown119/timetodo_v1/main/update.json
```

- App“我的 → 检查更新 → 更新源”预填此地址；留空恢复默认；可覆盖为其它 HTTPS update.json。
- 主清单失败时回退 `https://api.github.com/repos/Clown119/timetodo_v1/releases?per_page=100` → `/releases/latest`。
- 当前 manifest 为 `1.2.0` / versionCode 4；1.1.0、1.0.1、1.0.0 release 用户检查更新可发现 1.2.0 并升级。

## 发布新版本流程

1. 私人源码仓库用同一 release keystore 构建新版本（`assembleRelease`），记录 APK 大小、SHA-256、versionCode。
2. 创建 GitHub Release 并上传 release APK asset。
3. 更新 main 分支 `update.json`（version/versionCode 递增、assets[0] 指向新 asset；更新 publishedAt、notesMarkdown、releaseUrl）。
4. 在旧 release-signed 版本上检查更新 → 发现新版本 → 下载 → SHA-256 校验 → 系统安装器更新 → 安装回执。
5. 验证 `/releases?per_page=100` 与 `/releases/latest` JSON 均可解析。

## update.json（当前）

```json
{
  "schema": 1,
  "version": "1.2.0",
  "versionCode": 4,
  "notesMarkdown": "TimeTodo 1.2.0+3 — B4 子集：任务详情“计时记录”历史。\n\n- 新增：任务详情显示“计时记录 N”卡片；每次计时显示第 N 次、开始 → 结束/现在、暂停片段、当前状态（进行中/已暂停）与时长；已完成记录优先用持久化 elapsedSeconds，缺失时按墙钟减暂停推算；进行中/暂停会实时冻结显示。\n- 只读展示既有 TaskSession 数据；无数据库 schema 变化，旧数据与旧备份完全兼容。\n- 验证：JVM 295 tests / 0 failures / 17 suites（新增 SessionDigestTest 3 项）；connected 53 tests / 0 failures（含 35 条 Compose UI e2e，新增 SessionHistoryUiTest）。\n- 兼容：保留 1.1.0 的“复制今日清单”等全部功能；1.1.0+2 → 1.2.0+3 同一 release 签名升级。\n- 签名：release keystore（APK Signature Scheme v2），证书 DN `CN=TimeTodo, OU=Release, O=Clown119, L=Shanghai, ST=Shanghai, C=CN`，证书 SHA-256 `D7:EA:3B:F4:97:15:49:22:61:70:CC:FC:0C:B0:33:6A:B4:8D:EC:CF:B8:71:58:7C:C4:76:19:7F:83:40:15:39`。\n- 安装包：`TimeTodo-1.2.0+3-release.apk`，13,174,281 B；SHA-256：`fc34b0cf5de5c525ec5a73717657ae9523b53b7b6179761c1443a1710c463631`。\n\n说明：B 目前仅交付 B8 子集（复制今日清单）与 B4 子集（只读计时记录）；回收站/子任务/标签/优先级/批量/加密备份/AI 等其余 B 项未开始。",
  "releaseUrl": "https://github.com/Clown119/timetodo_v1/releases/tag/v1.2.0",
  "publishedAt": "2026-12-28T15:50:55Z",
  "assets": [
    {
      "name": "TimeTodo-1.2.0+3-release.apk",
      "url": "https://github.com/Clown119/timetodo_v1/releases/download/v1.2.0/TimeTodo-1.2.0+3-release.apk",
      "size": 13174281,
      "sha256": "fc34b0cf5de5c525ec5a73717657ae9523b53b7b6179761c1443a1710c463631"
    }
  ]
}
```

## 校验与复现

```powershell
(Get-FileHash .\TimeTodo-1.2.0+3-release.apk -Algorithm SHA256).Hash
# 期望（小写）
fc34b0cf5de5c525ec5a73717657ae9523b53b7b6179761c1443a1710c463631
```

2026-12-28 · TimeTodo 1.2.0+3（B4 子集：计时记录）。
