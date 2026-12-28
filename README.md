# TimeTodo · 公共发布与在线更新通道

> 本仓库只用于 **发布版本**（APK / update.json / Release notes），不包含源码。源码归档在私人仓库 `Clown119/timetodo_v1_codo`。

## 当前最新版本

| 版本 | 标签 | APK | 大小 | SHA-256 |
|---|---|---|---|---|
| **1.0.1+1**（release 签名） | `v1.0.1` | [TimeTodo-1.0.1+1-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.0.1/TimeTodo-1.0.1+1-release.apk) | 13,174,277 B | `5A83293D5A10C30B863615C4075CDC8D540A10CA907D20ED87042938B1FB4483` |
| 1.0.0+0（release 签名，基线） | `v1.0.0` | [TimeTodo-1.0.0-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.0.0/TimeTodo-1.0.0-release.apk) | 13,174,277 B | `D2D582B8C997ED2198B72FF7F83889CF1BAB34F1C04365655278C88084FC73EC` |

- 最新发布页：https://github.com/Clown119/timetodo_v1/releases/tag/v1.0.1
- **签名**：release 签名（APK Signature Scheme v2），证书 DN `CN=TimeTodo, OU=Release, O=Clown119, L=Shanghai, ST=Shanghai, C=CN`，证书 SHA-256 `D7:EA:3B:F4:97:15:49:22:61:70:CC:FC:0C:B0:33:6A:B4:8D:EC:CF:B8:71:58:7C:C4:76:19:7F:83:40:15:39`。1.0.0 与 1.0.1 使用同一签名，可相互升级。
- 旧的 1.0.0 debug 签名基线需卸载一次后才能安装 release 签名包；此后升级沿用同一签名。
- release 构建不带 debug 演示种子，首次启动为空库。
- 已知边界：OEM/ColorOS 真机桌面角标实际显示未验证；刷新失败恢复重试为手动实测；B 部分未开始。

## 默认在线更新源

```text
https://raw.githubusercontent.com/Clown119/timetodo_v1/main/update.json
```

- App“我的 → 检查更新 → 更新源”预填此地址；留空恢复默认；可覆盖为其它 HTTPS update.json。
- 主清单失败时回退 `https://api.github.com/repos/Clown119/timetodo_v1/releases?per_page=100` → `/releases/latest`（第 94–96 轮已实测）。
- 当前 manifest 为 `1.0.1` / versionCode 2；1.0.0 release 用户检查更新可发现 1.0.1 并升级。

## 发布新版本流程

1. 私人源码仓库用同一 release keystore 构建新版本（`assembleRelease`），记录 APK 大小、SHA-256、versionCode。
2. 创建 GitHub Release（如 `v1.1.0`）并上传 release APK asset。
3. 更新 main 分支 `update.json`（version/versionCode 递增、assets[0] 指向新 asset；更新 publishedAt、notesMarkdown、releaseUrl）。
4. 在旧 release-signed 版本上检查更新 → 发现新版本 → 下载 → SHA-256 校验 → 系统安装器更新 → 安装回执。
5. 验证 `/releases?per_page=100` 与 `/releases/latest` JSON 均可解析。

## update.json（当前）

```json
{
  "schema": 1,
  "version": "1.0.1",
  "versionCode": 2,
  "notesMarkdown": "TimeTodo 1.0.1+1 — 首个正式 release 签名升级版本（与 1.0.0 release 同一签名）。\n\n- 默认在线更新源：GitHub 公共发布仓库 Clown119/timetodo_v1 的 main/update.json；主清单失败时回退 GitHub Releases 列表 → latest。\n- 更新页：默认源预填/留空恢复、默认源说明与页脚文案更新；授权返回后清理过期提示；版本标签读取 BuildConfig。\n- 诊断信息：移除旧的重复“更新源未配置”行与无引用的旧更新占位代码；显示真实更新摘要。\n- 验证：JVM 289 tests / 0 failures / 15 suites；connected 51 tests / 0 failures（含 33 条 Compose UI e2e）。\n- 签名：release keystore（APK Signature Scheme v2），证书 DN `CN=TimeTodo, OU=Release, O=Clown119, L=Shanghai, ST=Shanghai, C=CN`，证书 SHA-256 `D7:EA:3B:F4:97:15:49:22:61:70:CC:FC:0C:B0:33:6A:B4:8D:EC:CF:B8:71:58:7C:C4:76:19:7F:83:40:15:39`。\n- 安装包：`TimeTodo-1.0.1+1-release.apk`，13,174,277 B；SHA-256：`5a83293d5a10c30b863615c4075cdc8d540a10ca907d20ed87042938b1fb4483`。\n- 升级路径：从已安装的 release-signed 1.0.0+0 通过默认源 → 发现新版本 → 下载 → SHA-256 校验 → 系统安装器更新 → 数据保留。旧 1.0.0 debug 签名包需先卸载一次（签名不同）。\n\n已知边界：OEM/ColorOS 真机桌面角标实际显示未验证；刷新失败恢复后的“重试”仍为手动实测；B 部分未开始。",
  "releaseUrl": "https://github.com/Clown119/timetodo_v1/releases/tag/v1.0.1",
  "publishedAt": "2026-12-28T11:52:44Z",
  "assets": [
    {
      "name": "TimeTodo-1.0.1+1-release.apk",
      "url": "https://github.com/Clown119/timetodo_v1/releases/download/v1.0.1/TimeTodo-1.0.1+1-release.apk",
      "size": 13174277,
      "sha256": "5a83293d5a10c30b863615c4075cdc8d540a10ca907d20ed87042938b1fb4483"
    }
  ]
}
```

## 校验与复现

```powershell
(Get-FileHash .\TimeTodo-1.0.1+1-release.apk -Algorithm SHA256).Hash
# 期望（小写）
5a83293d5a10c30b863615c4075cdc8d540a10ca907d20ed87042938b1fb4483
```

2026-12-28 · TimeTodo 1.0.1+1 正式 release 签名升级版本。
