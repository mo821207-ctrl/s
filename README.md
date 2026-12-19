# Stats

<a href="https://github.com/exelban/stats/releases"><p align="center"><img src="https://cdn.mac-stats.com/assets/icon.png" width="120"></p></a>

[![Stats](https://cdn.mac-stats.com/assets/images/menus.png)](https://github.com/exelban/stats/releases)
[![Stats](https://cdn.mac-stats.com/assets/images/popups.png)](https://github.com/exelban/stats/releases)

在選單列監控 macOS 系統狀態

## 安裝

### 手動安裝
下載最新版請點[這裡](https://github.com/exelban/stats/releases/latest/download/Stats.dmg)。
會下載名為 `Stats.dmg` 的檔案，打開後把 App 移到「應用程式」資料夾。

### Homebrew
用 Homebrew 安裝，打開終端機輸入：
```bash
brew install stats
```

### 無螢幕模式（SSH）
透過 SSH 遠端安裝 Stats 並設為遠端監控代理，執行：
```bash
curl -fsSL https://cdn.mac-stats.com/install.sh | bash
```
腳本會安裝 App、啟用 Remote 模組，並印出附授權碼的網址，在任何裝置開啟並登入 System Stats 帳號授權該機器。之後 Stats 會串流數據到你的帳號，並註冊為登入時自動啟動、停止時自動重啟。

Mac 需要有使用者登入工作階段才能執行 App（鎖定畫面可以）；完全無螢幕的機器會在下次登入時啟動。

### 解除安裝
執行 App 內附的解除安裝腳本（移除 SMC 輔助程式需要管理員權限）：
```bash
sh /Applications/Stats.app/Contents/Resources/Scripts/uninstall.sh
```

### 舊版
舊系統用的舊版可在[這裡](https://mac-stats.com/downloads)找到。

## 系統需求

Stats 支援 macOS 12（Monterey）以上。

不支援 macOS Beta 版，只支援正式版。

## 功能

Stats 是監控 macOS 系統的應用程式。

 - CPU 使用率
 - GPU 使用率
 - 記憶體用量
 - 磁碟用量
 - 網路用量
 - 電池電量
 - 風扇控制（不再維護）
 - 感測器資訊（溫度／電壓／功率）
 - 藍牙裝置
 - 多時區時鐘

## 常見問題

### 如何改變選單列圖示順序？
選單列項目的順序由 macOS 決定，不是 `Stats`，安裝後第一次重開機可能改變。

改變任何選單列圖示順序，macOS Mojave（10.14）以上：

1. 按住 ⌘（Command 鍵）。
2. 把圖示拖曳到選單列上想要的位置。
3. 放開 ⌘（Command 鍵）。

### Stats 圖示沒出現在選單列
macOS 26 在「系統設定 → 選單列」新增隱私控制，App 必須在那裡被明確允許才能顯示選單列項目。如果 Stats 有在執行、至少一個模組啟用、一個小工具啟用，但圖示都沒出現，幾乎就是這個原因。詳情請看[這裡](https://github.com/exelban/stats/issues)。

**解法：**打開**系統設定 → 選單列**，把 **Stats** 打開。

### 桌面小工具沒顯示數據
負責 App 與小工具溝通的系統程序（`chronod`）數據負載過高，Stats 預設關閉溝通。要啟用需在 Stats 設定打開 `macOS widgets` 選項。

**解法：**打開 **Stats 設定**，把 **macOS widgets** 打開。

### Wi-Fi 名稱顯示 Unknown
macOS 需要定位服務權限才能讀 Wi-Fi 名稱。如果 Stats 的權限關閉，名稱可能顯示 `Unknown` 且不跳權限視窗。

**解法：**打開**系統設定 → 隱私權與安全性 → 定位服務**，確認定位服務開啟並把 **Stats** 打開，然後結束並重開 Stats。

### 如何降低 Stats 的耗電或 CPU 用量？
Stats 盡量做到高效，但定期讀取部分數據本身成本不低，每個模組都有自己的「價格」。想降低耗電就關閉部分模組。最耗能的是 Sensors 和 Bluetooth，關閉後 CPU 用量和耗電最多可降約 50%。

### 風扇控制
風扇控制是舊版模式，不再更新或修復。沒從 App 移除是因為在舊 Mac 上還算堪用。作者歡迎透過 PR 修復或改進，但沒有時間提供支援。

### 感測器顯示的 CPU/GPU 核心數不正確
CPU/GPU 感測器只是 CPU/GPU 上的溫度區域，和核心數量或特定核心無關。

例如 CPU 通常分為效率與效能兩個叢集，各有多個溫度感測器，Stats 只是顯示這些感測器。「CPU Efficient Core 1」不代表單一效率核心的溫度，只是效率叢集裡的一個感測器。

另外每代 SoC 的感測器代碼都會改變，需要時間對應 SMC 數值。知道 Apple Silicon 感測器對應方式的人請聯絡作者。

### App 當機怎麼辦？
先確認使用最新版 Stats，修復可能已發布。已是最新版就搜尋開啟和已關閉的 issue。已有人回報就補充診斷資訊，不要重複開 issue。沒人回報就用錯誤回報表單，附上 Mac 型號、晶片、macOS 版本與 build、Stats 版本、重現步驟，以及 Console 的完整當機報告。

### 為什麼我的 issue 被關閉且沒回應？
多半是重複 issue 且已有解答，請搜尋已關閉的 issue。

### 外部 API
Stats 不收集任何遙測或分析數據，唯一外部請求是以下 API：

- https://api.mac-stats.com – 檢查更新
- https://ip.mac-stats.com – 取得公開 IPv4 和 IPv6 位址
- https://api.github.com – 更新檢查的備援

擔心這些請求可用 Little Snitch 之類的網路過濾 App 封鎖，代價是停用更新檢查，Network 模組也無法顯示公開 IP。

### 如何貢獻專案？
想開發新功能或發現問題，第一步是開 issue 討論。Pull Request 只接受已討論過的既有 issue，否則可能自動關閉。例外情況：語言修改、已實質貢獻過的貢獻者。

## 開源，但不開放貢獻

Stats 是開源專案，完整原始碼採 MIT 授權，可自由閱讀、學習、fork 和自建版本。

但它不開放外部貢獻。Stats 由一人開發維護，保持專案穩定一致優先於接受所有修改。審查外部程式碼、跨不同 Mac 與 macOS 版本測試、後續維護的時間，往往比自己寫還多。

因此未經討論的 Pull Request 通常不接受，可能未審查就關閉。想修改或新增功能請先開 issue 討論。例外是翻譯和語言修正，永遠歡迎，也歡迎已實質貢獻過的人。

支持專案最好的方式是回報錯誤、改進翻譯、透過 issue 提議。

## 支援語言

- English
- Polski
- Українська
- Русский
- 中文 (简体)
- Türkçe
- 한국어
- German
- 中文 (繁體)
- Spanish
- Vietnamese
- French
- Italian
- Portuguese (Brazil)
- Norwegian Bokmål
- 日本語
- Portuguese (Portugal)
- Czech
- Magyar
- Bulgarian
- Romanian
- Dutch
- Hrvatski
- Danish
- Catalan
- Indonesian
- Hebrew
- Slovenian
- Greek
- Persian
- Slovenský
- Thai
- Estonian
- Hindi
- Finnish
- Bengali
- Tamil

你可以協助新增語言或改進現有翻譯。

## 授權

[MIT License](https://github.com/exelban/stats/blob/master/LICENSE)
