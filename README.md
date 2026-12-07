# Sample_Project_RA6M3_ISP_Boot_loader_I2C

[繁體中文](README.md) | [English](README.en.md)

EK-RA6M3 的 I2C ISP Boot 範例，使用配對的 A3V1 映像與既有 ISP 封包。

- MCU／EVB：R7FA6M3AH3CFC／EK-RA6M3 v1。
- IDE／SDK：e² studio、FSP 6.7.0、LLVM Embedded Toolchain for Arm 22.1.0。
- 預設連線：100 kHz，7-bit Slave `0x20`。PC 透過 MCU Host Bridge 與裝置通訊。

## 建置與操作

1. 在 e² studio 匯入此工程，確認 FSP 6.7.0，執行 **Project → Build Project**。
2. 初次安裝使用版載 J-Link／SWD 下載配對 Boot 的 ELF／HEX。
3. 開啟 Tool，執行 **Open + Probe Host**，再選 **I2C ISP → Discover Target**。
4. 已在 App 時，執行一次 **Enter Boot**，再確認 live 狀態為 Boot。
5. 載入配對 App 的 `Debug/Sample_Project_RA6M3_ISP_Boot_loader_I2C_app_update.bin`，確認識別與連線條件，再執行 **Start Device Update**。
6. 以 END／EOT、APP_READY 與完整 256-byte installed metadata 確認結果。

App 由配對 Boot 啟動。App 的 HEX／BIN 僅涵蓋 App 區域，Boot 使用自己的 programmer 映像。

## 完整指南

[Markdown](docs/PROJECT_GUIDE.md) · [離線 HTML](docs/PROJECT_GUIDE.html) · [PDF](docs/PROJECT_GUIDE.pdf)

- [接線與供電](docs/PROJECT_GUIDE.html#接線與供電)
- [Boot mode 與版載 J-Link](docs/PROJECT_GUIDE.html#Boot-mode-與版載-J-Link)
- [機制與原始碼](docs/PROJECT_GUIDE.html#機制與原始碼)

配對工程：`Sample_Project_RA6M3_ISP_Boot_loader_I2C`、`Sample_Project_RA6M3_ISP_Boot_loader_I2C_app`。獨立傳輸工程：`Sample_Project_RA6M3_I2C_Slave_Transfer`。

J16 保持開路以執行使用者 Flash。J10 DEBUG USB 提供版載 J-Link／SWD 燒錄。
SCI7 Log 使用 J23 上的獨立 3.3 V 相容 USB-UART，與除錯連線分開。

## Boot 啟動與 RAM 執行

- Reset 先執行位於 Boot Flash 的 `__wrap_SystemInit()`。
- `Ra6m3BootCopyWords()` 在 `SystemInit()` 初始化 C 資料前，先載入 FSP 的 RAM-code section。此複製不使用未初始化的狀態或 libc helpers。
- 接著由 FSP 繼續正常啟動。Flash busy 期間的 IRQ handlers 與完整執行鏈維持在 RAM，App 與 Transfer 保留正常 FSP startup。
- 一般 Boot 建置會檢查實際 linked startup 順序。Boot 保持靜默。
- Boot 切換至 App stack 前，先解除自己的 MSP/PSP stack monitor。
- App 的 FSP `SystemInit()` 會設定並啟用自己的 stack-monitor 範圍。

## 角色與啟動流程

- 角色：Boot。
- [RA6M3／I2C Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RA6/architecture.html#boot-flow-ra6m3-i2c)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
- [實板驗證範圍、耗時與結果限制](https://released.github.io/slide_boot_loader_for_RA6/experiments.html#ra6m3-i2c-update-measurements).

## 實板驗證

- EK-RA6M3 v1 / R7FA6M3AH3CFC：IIC2、100 kHz、7-bit 位址 `0x20`。
- 獨立 Transfer 通過三次 PING/ECHO/counter 測試與三次 final live INFO 確認，不擦寫 Flash。
- 配對 Boot/App 通過 23,044-byte 正式 App 與 64 / 128 / 256 / 512 / 1024 / 1952 KiB 測試映像，皆確認 END CRC、APP_READY 與完整 256-byte installed metadata。
- Host counter assessment 保留 UNAVAILABLE。診斷 `LOG_DROP` 代表有界文字輸出遺失，不能據此認定 I2C 二進位封包遺失。
- [量測、來源識別與結果限制](https://released.github.io/slide_boot_loader_for_RA6/experiments.html#ra6m3-i2c-update-measurements)。
