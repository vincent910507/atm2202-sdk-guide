# ATM2202 模組的 SDK 尋找指南

使用 ATM2202 模組開發時，可向 Atmosic 原廠尋找 **Atmosic SDK 5.1.0**。本專案曾使用該版本中的 `ATM22xx-x0x` 平台與 `BOARD=m2202`，完成 GPIO 範例的編譯與連結驗證。

本指南提供原廠來源與版本辨識資訊。SDK 請直接向原廠取得，並依原廠授權使用。

## 原廠下載來源

- [Atmosic SDK 原廠下載入口](https://atmosic.com/download/3179/)
- [Atmosic 官方網站](https://atmosic.com/)
- [Atmosic SDK 授權條款](https://atmosic.com/legal_sdk-license/)

本專案於 **2026-11-08** 從上述下載入口取得 Atmosic SDK 5.1.0 Windows 套件，解包後的安裝程式名稱為 `AtmosicSDK_Inst_5.1.0.exe`。這是當時成功取得的來源紀錄，不保證該網址目前仍可直接下載。

若連結失效、要求登入或下載內容已變更，請透過原廠網站聯絡支援，提供模組型號、晶片完整料號及修訂資訊，詢問相容的 ATM2 SDK；需要本專案相同環境時，可明確詢問 **SDK 5.1.0、ATM22xx-x0x、m2202**。

## 如何確認找到的版本

解包後檢查下列內容：

| 項目 | 本專案使用的內容 |
| --- | --- |
| SDK 根目錄 | `atmosic_sdk/` |
| SDK 版本檔 | `atmosic_sdk/version.h`，版本定義為 `5.1.0` |
| 平台目錄 | `platform/atm2/ATM22xx-x0x/` |
| 板型參數 | `BOARD=m2202` |
| GPIO 範例 | `platform/atm2/ATM22xx-x0x/examples/GPIO/` |
| Windows 環境說明 | `tools/README.Windows` |
| 套件自附工具 | GNU Arm Embedded Toolchain 10.3-2021.07（GCC 10.3.1）、MSYS2／GNU Make 4.3 |

**SDK 5.1.0 套件同時包含 x0x 與 x1x 平台。** 本專案驗證的是 x0x／E3c；其他 ATM2202 模組仍須確認晶片修訂、ROM 與所選平台相容，不能只依模組名稱決定。

本專案的 GPIO 編譯驗證不代表所有模組或所有 SDK 功能皆已通過硬體驗證。

## 下載檔案的比對資訊

本專案保存的原始下載 ZIP 大小為 **657,392,729 bytes**，SHA-256 為：

```text
ad3fa0240fedaab604a18a0d208d68b34209857bfb6d35579b7606338e4fa88c
```

這個雜湊僅用於比對本專案當時取得的 ZIP；若原廠重新封裝套件，雜湊可能不同，須再核對來源與內容。

指南整理日期：2026-11-28。
