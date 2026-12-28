# TimeTodo · 公共发布与在线更新通道

> 本仓库只用于 **发布版本**（APK / update.json / Release notes），不包含源码。源码归档在私人仓库 `Clown119/timetodo_v1_codo`。

## 当前最新版本

| 版本 | 标签 | APK | 大小 | SHA-256 |
|---|---|---|---|---|
| 1.0.0+0（release 签名） | `v1.0.0` | [TimeTodo-1.0.0-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.0.0/TimeTodo-1.0.0-release.apk) | 13,174,277 B | `D2D582B8C997ED2198B72FF7F83889CF1BAB34F1C04365655278C88084FC73EC` |

- 发布页：https://github.com/Clown119/timetodo_v1/releases/tag/v1.0.0
- **签名**：release 签名（APK Signature Scheme v2），证书 DN `CN=TimeTodo, OU=Release, O=Clown119, L=Shanghai, ST=Shanghai, C=CN`，证书 SHA-256 `D7:EA:3B:F4:97:15:49:22:61:70:CC:FC:0C:B0:33:6A:B4:8D:EC:CF:B8:71:58:7C:C4:76:19:7F:83:40:15:39`。
- 此前的 1.0.0 debug 签名基线需卸载一次后才能安装本包（签名不同）；此后升级均沿用同一 release 签名。
- release 构建不带 debug 演示种子，首次启动为空库。
- 已知边界：OEM/ColorOS 真机桌面角标实际显示未验证；刷新失败恢复重试为手动实测；B 部分未开始。

## 默认在线更新源

```text
https://raw.githubusercontent.com/Clown119/timetodo_v1/main/update.json
```

- App 里“我的 → 检查更新 → 更新源”会预填此地址；点“保存并检查”即可检查最新 `update.json`。
- 留空 = 恢复默认源；填写其它 HTTPS `update.json` 地址可覆盖。
- 主清单失败时回退 `https://api.github.com/repos/Clown119/timetodo_v1/releases?per_page=100` → `/releases/latest`（均已在第 94–96 轮实测）。
- 当前 1.0.0+0 与 manifest `1.0.0` 相同，检查结果为“已是最新版本”。

## 发布新版本流程

1. 在私人源码仓库用**同一 release keystore** 构建新版本（`assembleRelease`），记录 APK 大小、SHA-256 与 versionCode。
2. 在本仓库创建 GitHub Release（如 `v1.1.0`），上传 release APK asset。
3. 更新 main 分支 `update.json`：version/versionCode 递增；assets[0] 指向新 asset 的 name/url/size/sha256；更新 publishedAt、notesMarkdown、releaseUrl。
4. 在旧 release-signed 版本上“检查更新”→ 发现新版本 → 下载 → SHA-256 校验 → 系统安装器更新 → 安装回执。
5. 验证 `/releases?per_page=100` 与 `/releases/latest` 的 JSON 均可被 App 解析。

## update.json（当前）

```json
{
  "schema": 1,
  "version": "1.0.0",
  "versionCode": 1,
  "notesMarkdown": "TimeTodo 1.0.0+0 首个公开基线版本（正式 release 签名，APK Signature Scheme v2）。\n\n- 包含：今日时间余额与任务、任务详情与计时、快速添加与模板、分组管理与排序、搜索、回顾（日期预览/自定义范围/周月视角）、设置、本地/剪贴板备份与恢复、更新检查下载安装。\n- 默认在线更新源：本仓库 main 分支 update.json；主清单不可用时自动回退 GitHub Releases 列表 / latest API（第 96 轮已实测 latest）。\n- 验证：JVM 289 tests / 0 failures / 15 suites；connected 49 tests / 0 failures（含 31 条 Compose UI e2e）。\n- release 签名证书：DN `CN=TimeTodo, OU=Release, O=Clown119, L=Shanghai, ST=Shanghai, C=CN`；证书 SHA-256 `D7:EA:3B:F4:97:15:49:22:61:70:CC:FC:0C:B0:33:6A:B4:8D:EC:CF:B8:71:58:7C:C4:76:19:7F:83:40:15:39`。\n- 安装包：`TimeTodo-1.0.0-release.apk`，13,174,277 B；SHA-256：`d2d582b8c997ed2198b72ff7f83889cf1bab34f1c04365655278c88084fc73ec`。\n- 注意：此前的 1.0.0 debug 签名基线不能覆盖安装本包（签名不同），需先卸载一次；此后升级均使用同一 release 签名。release 构建不带 debug 演示种子，首次启动为空库。\n\n已知边界：OEM/ColorOS 真机桌面角标实际显示未验证（mock provider 只验证调用路径）；刷新失败恢复后的“重试”为手动实测；B 部分（回收站/子任务/标签/批量/加密备份/AI 等）尚未开始。\n\n源码归档：私有仓库 Clown119/timetodo_v1_codo。",
  "releaseUrl": "https://github.com/Clown119/timetodo_v1/releases/tag/v1.0.0",
  "publishedAt": "2026-12-28T11:47:46Z",
  "assets": [
    {
      "name": "TimeTodo-1.0.0-release.apk",
      "url": "https://github.com/Clown119/timetodo_v1/releases/download/v1.0.0/TimeTodo-1.0.0-release.apk",
      "size": 13174277,
      "sha256": "d2d582b8c997ed2198b72ff7f83889cf1bab34f1c04365655278c88084fc73ec"
    }
  ]
}
```

## 校验与复现

```powershell
(Get-FileHash .\TimeTodo-1.0.0-release.apk -Algorithm SHA256).Hash
# 期望（小写）
d2d582b8c997ed2198b72ff7f83889cf1bab34f1c04365655278c88084fc73ec
```

2026-12-28 · release 签名基线发布（TimeTodo 1.0.0+0）。
