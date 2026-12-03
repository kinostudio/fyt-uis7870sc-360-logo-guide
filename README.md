# UIS7870 360 車機 Logo 更新方法

本文記錄在一台 FYT UIS7870SC 車機上調查到的 360 Logo 資源路徑與 OEM 更新流程。它是研究筆記，不是適用所有車機的通用韌體，也不保證更新只會改 Logo 或保留使用者資料。

## Logo 檔案位置與命名

廠商提供的示意圖要求使用 PNG，檔名為 `logo_360.png`，放在小寫的 `oem` 資料夾內。360 App 會檢查以下外部資源路徑：

1. `/oem/oem/logo_360.png`
2. `/odm/oem/logo_360.png`

在該車機上，`/oem` 可讀寫掛載，但一般 ADB shell 沒有目錄寫入權限；`/odm` 是唯讀。不要把「掛載可寫」誤認為一般 App 或 shell 一定有權限直接覆寫。

更新媒體的檔案結構需依車機廠商提供的流程放置，示意如下：

```text
USB_ROOT/
├── oem/
│   └── logo_360.png
└── 廠商指定的更新檔案（只使用與本機型／版本相符的檔案）
```

本次檢查過的一個 Logo-only 候選壓縮包，根目錄只有 `lsec6318update` 與 `oem/logo_360.png`，沒有放入 `6318_1.zip`。這是單一候選包的觀察，不代表可任意從其他韌體抽取更新器使用；更新器必須與車機平台／版本相符，並遵循廠商流程。

廠商示例為 130 × 68 PNG。實際 Logo 的像素尺寸、透明背景、留白和垂直位置應先在相同 360 App 版面預覽，因為畫面容器與圖片內容都會影響視覺位置。

## OEM 更新器的調查結果

對 6318 更新器 `lsec6318update` 的靜態檢查顯示：偵測到更新來源根目錄有 `oem` 子目錄時，更新器會進入 OEM 複製分支；該分支使用遞迴複製並設定目錄權限。這與 360 App 從 `/oem/oem/logo_360.png` 載入圖片的路徑相符。

這是更新器程式碼的靜態分析結果，不足以證明任意 USB 套件都會執行該分支，也不能證明伴隨的更新流程不會更新 Android 系統分區。請只採用廠商為本機型、本版本指定的更新入口與檔案結構。

## 重要風險與界線

- 不要把 `oem/logo_360.png` 與來源不明的升級檔混用，也不要把完整 OTA 當成 Logo 專用包。
- 本研究檢查到的 `6318_1.zip` 是 A/B OTA，payload 涉及 23 個分區。即使 manifest 沒有列出 `userdata`，也不能據此保證帳號、行程或其他 App 資料一定保留。
- 不要公開或轉傳原廠 OTA、更新器二進位檔、車主的 Logo 原圖、車機備份、行程資料、VIN、ADB 配對碼或裝置連線資訊。此 repo 只發布方法與限制。
- 更新前保留原 Logo、USB 檔案副本及獨立資料備份；若廠商流程不清楚或版本不符，先不要套用。
- 不需要為替換 Logo 嘗試 root、解鎖 bootloader 或刷寫系統分區；本文沒有提供這些操作。

## 更新後驗收

1. 確認 360 App 正常開啟，Logo 顯示、比例、垂直位置與邊距符合預覽。
2. 確認其他畫面、倒車雷達與攝影機功能正常。
3. 確認 Google 帳號、路趣行程及其他重要資料仍在；不要只以 Logo 出現判定整個更新安全。
4. 記錄車機型號、系統／360 App 版本、使用的更新流程、截圖與結果。分享紀錄前移除個人與裝置識別資料。

## 適用範圍

此流程的資源路徑與更新器分析來自單一 UIS7870SC／6318 平台的調查。車主後續回報實機 Logo 已替換；但此 repo 沒有原廠更新器、OTA 或 Logo 原圖，無法讓讀者直接重現同一更新。其他 FYT 型號、更新器版本、360 App 版本或廠商客製流程都需重新確認；單機成功不構成對其他車機或資料保留行為的保證。

## English summary

This repository documents the external `logo_360.png` path and an OEM-directory branch found by static inspection of a 6318 updater on one FYT UIS7870SC unit. It does not include the proprietary OTA, updater binaries, the owner's logo, or vehicle data. The examined full OTA updates multiple partitions; do not treat it as a logo-only package or assume user data is preserved. Verify the exact vendor procedure and firmware compatibility before use.
