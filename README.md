# ATM2202 模組的 SDK 指南

使用 ATM2202 模組開發時，可向 Atmosic 原廠尋找 **Atmosic SDK 5.1.0**。本專案曾使用該版本中的 `ATM22xx-x0x` 平台與 `BOARD=m2202`，完成 GPIO 範例的編譯與連結驗證。

本指南提供原廠來源與版本辨識資訊。

## 原廠下載來源

[開啟 SDK 原廠下載頁](https://vincent910507.github.io/atm2202-sdk-guide/) → 點擊「前往原廠下載 SDK 5.1.0」。

原廠入口會將帶有 GitHub 來源標頭（Referer）的請求轉向首頁；下載頁的按鈕不傳送來源標頭。

也可以複製下列網址，直接貼到瀏覽器網址列後按 Enter：

```text
https://atmosic.com/download/3179/
```

請使用上方下載頁或複製網址的方式；直接從 GitHub 點擊原廠網址可能跳回首頁。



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

