# TimeTodo 1.0.0+0 · 公共发布与在线更新通道

> 本仓库只用于 **发布版本**（APK / update.json / Release notes），不包含源码。源码归档在私人仓库 `Clown119/timetodo_v1_codo`。

## 当前最新版本

| 版本 | 标签 | APK | 大小 | SHA-256 |
|---|---|---|---|---|
| 1.0.0+0 | `v1.0.0` | [TimeTodo-1.0.0+0-debug.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.0.0/TimeTodo-1.0.0+0-debug.apk) | 20,285,554 B | `37A89883F306FB1EA305F11BAB4CE16D6128963679EA811CA7BAC1B9CF4FDFF2` |

- 发布页：https://github.com/Clown119/timetodo_v1/releases/tag/v1.0.0
- 安装包为 **debug 签名**，仅本地验证；正式分发前请替换为正式签名的 release 构建。
- 已知边界：OEM/ColorOS 真机桌面角标实际显示未验证；`/releases/latest` 真实回退未单独触发；刷新失败恢复重试为手动实测；B 部分未开始。

## 默认在线更新源

TimeTodo 1.0.0+0 起默认更新源：

```text
https://raw.githubusercontent.com/Clown119/timetodo_v1/main/update.json
```

- App 里“我的 → 检查更新 → 更新源”会预填此地址；点“保存并检查”即可检查本仓库的最新 `update.json`。
- 留空 = 恢复默认源；填写其它 HTTPS `update.json` 地址可覆盖。
- 主清单请求失败时，App 会从 `raw.githubusercontent.com` 地址推导出 `https://api.github.com/repos/Clown119/timetodo_v1`，依次回退 `/releases?per_page=100`（最高合格版本的 APK asset）与 `/releases/latest`。
- 当前版本 1.0.0+0 与最新 manifest 的 `1.0.0` 相同，检查结果为“已是最新版本”。

## 发布新版本流程

1. 在私人源码仓库构建并验证新版本；记录 APK 的大小与 SHA-256。
2. 在本仓库创建 GitHub Release（标签如 `v1.1.0`），上传新 APK asset。
3. 更新本仓库 main 分支的 `update.json`：
   - `version` / `versionCode` 填新版本（`versionCode` 必须大于旧版）；
   - `assets[0].name` / `url` / `size` / `sha256` 指向新 Release asset；
   - 更新 `publishedAt`、`notesMarkdown`、`releaseUrl`。
4. 在模拟器/真机上打开“检查更新”→ 应显示“发现新版本”→ 下载→ SHA-256 校验→ 系统安装。
5. 查看 GitHub `/releases?per_page=100` 与 `/releases/latest` 的 JSON 均可被 App 解析（字段：`tag_name`、`body`、`assets[].name/browser_download_url/size/digest`）。

## update.json（当前）

```json
{
  "schema": 1,
  "version": "1.0.0",
  "versionCode": 1,
  "notesMarkdown": "TimeTodo 1.0.0+0 首个公开基线版本（公开 release 通道）。\n\n- 包含：今日时间余额与任务、任务详情与计时、快速添加与模板、分组管理与排序、搜索、回顾（日期预览/自定义范围/周月视角）、设置、本地/剪贴板备份与恢复、更新检查下载安装。\n- 默认在线更新源：本仓库 main 分支 update.json（raw.githubusercontent.com/Clown119/timetodo_v1/main/update.json）；主清单不可用时自动回退 GitHub Releases 列表 / latest API。\n- 验证：JVM 289 tests / 0 failures / 15 suites；connected 48 tests / 0 failures（含 30 条 Compose UI e2e）。\n- 安装包为 debug 签名，仅用于本地验证；正式发布前应改用正式签名的 release 构建。\n- SHA-256：37a89883f306fb1ea305f11bab4ce16d6128963679ea811ca7bac1b9cf4fdff2\n\n已知边界：OEM/ColorOS 真机桌面角标实际显示未验证（仅 mock provider 调用路径测试）；/releases/latest 真实网络回退路径未单独触发；刷新失败恢复后的重试为手动实测；B 部分（回收站/子任务/标签/批量/加密备份/AI 等）尚未开始。\n\n源码归档：私有仓库 Clown119/timetodo_v1_codo。",
  "releaseUrl": "https://github.com/Clown119/timetodo_v1/releases/tag/v1.0.0",
  "publishedAt": "2026-12-27T15:33:38Z",
  "assets": [
    {
      "name": "TimeTodo-1.0.0+0-debug.apk",
      "url": "https://github.com/Clown119/timetodo_v1/releases/download/v1.0.0/TimeTodo-1.0.0+0-debug.apk",
      "size": 20285554,
      "sha256": "37a89883f306fb1ea305f11bab4ce16d6128963679ea811ca7bac1b9cf4fdff2"
    }
  ]
}
```

## 校验与复现

```powershell
# 下载 APK 后计算 SHA-256
(Get-FileHash .\TimeTodo-1.0.0+0-debug.apk -Algorithm SHA256).Hash
# 期望（小写）
37a89883f306fb1ea305f11bab4ce16d6128963679ea811ca7bac1b9cf4fdff2
```

2026-12-27 · 由 TimeTodo 1.0.0+0 交付自动发布。
