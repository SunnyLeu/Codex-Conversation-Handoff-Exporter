# 2.4.0 變更說明

## 工具鏈與相依套件

- Rust 工具鏈及 MSRV 同步至 1.100.1，產品 Handoff Schema 維持 1.0。
- 整合直接及遞移 Cargo 相依套件更新，包含 chrono 0.4.46、indexmap 2.15.0、memchr 2.8.4、serde 1.0.230、serde_json 1.0.157、sha2 0.11.3、walkdir 3.1.0、windows-sys 0.101.0、find-msvc-tools 0.1.18，以及 pin-project-lite 0.2.19。Registry 相依套件由 124 個調整為 126 個，原生 Zstandard 維持 1.6.0。
- Latest Compatibility 保留不相容及固定版本更新，將遞移相依交由 Cargo 線上解析，下載鎖定套件並驗證完整相依圖，避免 cargo-edit 的離線遞迴更新受快取及撤回版本限制。
- 維持既有專案歸屬、匯出完整性、來源保全與 GitHub App 自動 CI 規則；不啟用自動合併或正式發布。

實際建置及驗收範圍以此版本的正式驗收紀錄為準。
