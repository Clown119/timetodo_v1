# TimeTodo · 公共发布与在线更新通道

> 本仓库只用于 **发布版本**（APK / update.json / Release notes），不包含源码。源码归档在私人仓库 `Clown119/timetodo_v1_codo`。

## 当前最新版本

| 版本 | 标签 | APK | 大小 | SHA-256 |
|---|---|---|---|---|
| **1.6.0+7**（release 签名） | `v1.6.0` | [TimeTodo-1.6.0+7-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.6.0/TimeTodo-1.6.0+7-release.apk) | 13,190,661 B | `7F19F357E7998A37BE898459B47F54CBC78123A3975EA5978403869385DE2502` |
| 1.5.0+6（release 签名） | `v1.5.0` | [TimeTodo-1.5.0+6-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.5.0/TimeTodo-1.5.0+6-release.apk) | 13,190,661 B | `637969890DBBB126649DCBCB953C987E00D21DF934F505FDAF00CAE0DAE62A9D` |
| 1.4.0+5（release 签名） | `v1.4.0` | [TimeTodo-1.4.0+5-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.4.0/TimeTodo-1.4.0+5-release.apk) | 13,174,281 B | `7CFB90B4410A5368B62716600C288A5BF8F976D474FE6A9128CE793DDE0980A7` |
| 1.3.0+4（release 签名） | `v1.3.0` | [TimeTodo-1.3.0+4-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.3.0/TimeTodo-1.3.0+4-release.apk) | 13,174,277 B | `483BBBEBF6D9155C41399C1DB982E91A08499C2D88CECB53568C6BC1CDB5770F` |
| 1.2.0+3（release 签名） | `v1.2.0` | [TimeTodo-1.2.0+3-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.2.0/TimeTodo-1.2.0+3-release.apk) | 13,174,281 B | `FC34B0CF5DE5C525EC5A73717657AE9523B53B7B6179761C1443A1710C463631` |
| 1.1.0+2（release 签名） | `v1.1.0` | [TimeTodo-1.1.0+2-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.1.0/TimeTodo-1.1.0+2-release.apk) | 13,174,277 B | `A8902094CE18145DC97242E7E09D80DB446F2D5310B18C74999A773472D82863` |
| 1.0.1+1（release 签名） | `v1.0.1` | [TimeTodo-1.0.1+1-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.0.1/TimeTodo-1.0.1+1-release.apk) | 13,174,277 B | `5A83293D5A10C30B863615C4075CDC8D540A10CA907D20ED87042938B1FB4483` |
| 1.0.0+0（release 签名，基线） | `v1.0.0` | [TimeTodo-1.0.0-release.apk](https://github.com/Clown119/timetodo_v1/releases/download/v1.0.0/TimeTodo-1.0.0-release.apk) | 13,174,277 B | `D2D582B8C997ED2198B72FF7F83889CF1BAB34F1C04365655278C88084FC73EC` |

- 最新发布页：https://github.com/Clown119/timetodo_v1/releases/tag/v1.6.0
- **签名**：release 签名（APK Signature Scheme v2），证书 DN `CN=TimeTodo, OU=Release, O=Clown119, L=Shanghai, ST=Shanghai, C=CN`，证书 SHA-256 `D7:EA:3B:F4:97:15:49:22:61:70:CC:FC:0C:B0:33:6A:B4:8D:EC:CF:B8:71:58:7C:C4:76:19:7F:83:40:15:39`。1.0.0 / 1.0.1 / 1.1.0 / 1.2.0 / 1.3.0 / 1.4.0 / 1.5.0 / 1.6.0 同一签名，可相互升级。
- 1.6.0+7 为 B7 子集（最近搜索历史）；1.5.0 为 B1 安全修复；1.4.0 为 CSV 导出；1.3.0 为完整性只读检查；1.2.0 为计时记录；1.1.0 为复制今日清单；其余 B 项未开始。
- 旧的 1.0.0 debug 签名基线需卸载一次后才能安装 release 签名包；此后升级沿用同一签名。release 构建不带 debug 演示种子，首次启动为空库。
- 已知边界：OEM/ColorOS 真机桌面角标实际显示未验证；旧 1.0.0 debug 安装需一次性卸载。

## 默认在线更新源

```text
https://raw.githubusercontent.com/Clown119/timetodo_v1/main/update.json
```

- App“我的 → 检查更新 → 更新源”预填此地址；留空恢复默认；可覆盖为其它 HTTPS update.json。
- 主清单失败时回退 `https://api.github.com/repos/Clown119/timetodo_v1/releases?per_page=100` → `/releases/latest`。
- 当前 manifest 为 `1.6.0` / versionCode 8；1.5.0 及更早 release 用户检查更新可发现 1.6.0 并升级。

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
  "version": "1.6.0",
  "versionCode": 8,
  "notesMarkdown": "TimeTodo 1.6.0+7 — B7 子集：最近搜索历史。\n\n- 新增：离开搜索页时记住非空查询（trim、忽略空白、忽略大小写去重、最新在前、最多 8 条）；本地 SharedPreferences 持久化，不联网、无数据库 schema 变化。\n- 搜索页空查询时显示“最近搜索”标签，可点击直接重新搜索；提供“清空”一键清除历史；原“试试从这里开始”示例仍保留。\n- 验证：JVM 307 tests / 0 failures / 21 suites（新增 SearchHistoryTest 3 项）；connected 57 tests / 0 failures（含 39 条 Compose UI e2e，新增 SearchHistoryUiTest：搜索“周报”→返回→再进搜索→清除关键词→最近搜索可见→点击重搜→清空历史）。\n- 兼容：保留 1.5.0 安全修复等全部功能；旧数据/旧备份兼容；1.5.0+6 → 1.6.0+7 同一 release 签名升级。\n- 签名：release keystore（APK Signature Scheme v2），证书 DN `CN=TimeTodo, OU=Release, O=Clown119, L=Shanghai, ST=Shanghai, C=CN`，证书 SHA-256 `D7:EA:3B:F4:97:15:49:22:61:70:CC:FC:0C:B0:33:6A:B4:8D:EC:CF:B8:71:58:7C:C4:76:19:7F:83:40:15:39`。\n- 安装包：`TimeTodo-1.6.0+7-release.apk`，13,190,661 B；SHA-256：`7f19f357e7998a37be898459b47f54cbc78123a3975ea5978403869385de2502`。\n\n说明：B 目前交付 B8 子集（复制今日清单、CSV 导出）、B4 子集（只读计时记录）、B1 子集（完整性只读检查、安全修复）、B7 子集（最近搜索）；回收站/操作历史、子任务/标签/优先级/批量、选择性/加密备份、AI 等其余 B 项未开始。",
  "releaseUrl": "https://github.com/Clown119/timetodo_v1/releases/tag/v1.6.0",
  "publishedAt": "2026-12-28T21:10:07Z",
  "assets": [
    {
      "name": "TimeTodo-1.6.0+7-release.apk",
      "url": "https://github.com/Clown119/timetodo_v1/releases/download/v1.6.0/TimeTodo-1.6.0+7-release.apk",
      "size": 13190661,
      "sha256": "7f19f357e7998a37be898459b47f54cbc78123a3975ea5978403869385de2502"
    }
  ]
}
```

## 校验与复现

```powershell
(Get-FileHash .\TimeTodo-1.6.0+7-release.apk -Algorithm SHA256).Hash
# 期望（小写）
7f19f357e7998a37be898459b47f54cbc78123a3975ea5978403869385de2502
```

2026-12-29 · TimeTodo 1.6.0+7（B7 子集：最近搜索历史）。
