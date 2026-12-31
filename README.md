# MacHelpdesk

把原本要找 IT 處理的 Mac 問題交給 agent：網路怪怪的慢、印表機找不到、換地方要重新設定。

每個工具都照同一個順序做事：先量測，再判讀，最後才動手。量不到的就說量不到，不猜。

這個 repo 是 MacHelpdesk 的入口：Claude Code plugin marketplace 的索引，加上整個系列共用的規則。每個工具有自己的 repo。

## 工具

| 工具 | 做什麼 | 形式 |
|---|---|---|
| [`mac-printer`](https://github.com/MacHelpdesk/mac-printer) | 連不到網路印表機時，找出它在網路的哪一層並修好佇列；依目前連得到哪台印表機自動切換預設印表機 | Claude Code plugin、bash 腳本 |
| [`mac-dropbox`](https://github.com/MacHelpdesk/mac-dropbox) | Dropbox 卡住不同步時，量測 Dropbox 與 File Provider 的狀態，對照已知問題的知識庫找出原因並處理；整理 Dropbox 資料夾裡的檔案之前，確認哪些是僅線上的、需要時先問再下載。plugin 帶 hook：每則訊息、每個 Bash 指令與每次 Read 都會啟動一支很短的腳本，在用得上時提醒 Claude 有這兩個 skill（提到 Dropbox、工作目錄或要動的檔案在 Dropbox 資料夾裡）；hook 只附提醒，不擋任何指令 | Claude Code plugin、bash 腳本 |
| [`mac-timemachine-fix`](https://github.com/MacHelpdesk/mac-timemachine-fix) | 時光機一直失敗時，量測設定、本機參考快照、剩餘空間與 backupd 的 log，對照已知問題的知識庫找出原因；量出常見的可排除位置，幫你決定排除清單 | Claude Code plugin、bash 腳本 |
| [`mac-resource-diagnose`](https://github.com/MacHelpdesk/mac-resource-diagnose) | Mac 變慢時，量測 CPU 負載、記憶體壓力與 swap、最吃資源的程序，以及登入時會自己啟動的背景項目，對照已知狀況的知識庫分辨是哪一種。九個 skill：每一種資源一對 diagnose（只量測）與 fix（先問才動手），兩個總入口，加上 suspect-diagnose：查某一支可疑程式是什麼、誰開的、還有沒有用 | Claude Code plugin、bash 腳本 |
| [`mac-resource-monitor`](https://github.com/MacHelpdesk/mac-resource-monitor) | 選單列 App，持續顯示 CPU 被哪個 App 或哪個 Claude Code session 用掉，保留最近 6 小時；記憶體快用完時，先暫停正在暴增的程式再問你 | [App](https://github.com/MacHelpdesk/mac-resource-monitor/releases/latest)，適用於 Apple 晶片 |
| [`mac-disk-space`](https://github.com/MacHelpdesk/mac-disk-space) | 磁碟快滿時，量出空間去哪了（各卷、時光機本機快照、記憶體交換檔、常見的快取與下載位置），一個位置一列讓你逐項決定，只處理你點名的那幾列；也能只處理時光機本機快照。雲端同步資料夾只能改成僅線上，不刪除 | Claude Code plugin、bash 腳本 |
| [`mac-icloud-offload`](https://github.com/MacHelpdesk/mac-icloud-offload) | 把影音檔搬進 iCloud 雲碟，上傳完成後改成僅線上，讓本機那一份不再佔空間。搬移與改成僅線上都先列出固定的確認格式，同意才做；沒有回報為已上傳的檔案不會被改成僅線上 | Claude Code plugin、bash 腳本 |
| [`mac-remote-offload`](https://github.com/MacHelpdesk/mac-remote-offload) | 把影音檔經 SSH 搬到另一台 Mac 的磁碟：兩邊的 SHA-256 相同才刪除本機那一份，本機留下搬移紀錄（原始路徑、在另一台 Mac 上的路徑、checksum），之後可以查檔案在哪、照紀錄搬回原位 | Claude Code plugin、bash 腳本 |
| [`che-vpn`](https://github.com/MacHelpdesk/che-vpn) | 用自然語言管理 Pulse VPN：列出、連線、中斷、新增與移除連線，不必安裝廠商的用戶端。網址、帳密與驗證碼都由你在本機輸入，不經過 AI | Claude Code plugin、Swift App 與 CLI |
| [`mac-system`](https://github.com/MacHelpdesk/mac-system) | 設計中。系統記了過熱緊急訊號、或 Mac 自己重開之後，說明發生了什麼：背景記錄、開蓋或重開後回報、重開原因的判讀。不量溫度 | （尚無 plugin） |
| [`mac-network-test`](https://github.com/MacHelpdesk/mac-network-test) | 網路很慢、一直斷時，量出問題在這條連線（有線或 Wi-Fi）、閘道還是之後的線路；並排比較有線與 Wi-Fi，也能測網速、分辨是被限速還是被塞住。只量測，不改設定 | Claude Code plugin、Swift CLI |
| [`mac-trackpad-test`](https://github.com/MacHelpdesk/mac-trackpad-test) | 觸控板檢測：死區、點按、Force Touch、捲動、手勢 | Swift |

## 安裝 plugin

```bash
/plugin marketplace add MacHelpdesk/mac-helpdesk
/plugin install mac-printer@mac-helpdesk
/plugin install mac-dropbox@mac-helpdesk
/plugin install mac-timemachine-fix@mac-helpdesk
/plugin install mac-resource-diagnose@mac-helpdesk
/plugin install mac-disk-space@mac-helpdesk
/plugin install che-vpn@mac-helpdesk
```

`mac-printer` 在 0.2.0 之前叫 `mac-printer-setup`；裝過舊名稱的話先 `/plugin uninstall mac-printer-setup@mac-helpdesk`，再安裝新名稱，用過自動切換的再跑一次它的 `install`。

`mac-dropbox` 在 0.7.0 之前叫 `mac-dropbox-fix`；裝過舊名稱的話先 `/plugin uninstall mac-dropbox-fix@mac-helpdesk`，再安裝新名稱。

`che-vpn` 原本在 `psychquant-claude-plugins`；從那裡裝過的話先 `/plugin uninstall che-vpn@psychquant-claude-plugins`，再從這裡安裝。連線設定與已存的帳密不受影響。

目前透過 marketplace 安裝的有 `mac-printer`、`mac-dropbox`、`mac-timemachine-fix`、`mac-resource-diagnose`、`mac-disk-space`、`mac-icloud-offload`、`mac-remote-offload` 與 `che-vpn`。`mac-resource-monitor` 從 [GitHub Releases](https://github.com/MacHelpdesk/mac-resource-monitor/releases/latest) 下載。另外兩個工具照各自 repo 的 README 編譯使用。

## 結構

```
mac-helpdesk/                          # 這個 repo
├── .claude-plugin/marketplace.json    # 索引：每個 plugin 指向該工具 repo 的 plugin/ 子目錄
├── scripts/clone-tools.sh             # 把所有工具 repo clone 進 tools/
└── tools/                             # 各工具的 repo（這個 repo 不追蹤 tools/）
    ├── mac-printer/
    ├── mac-dropbox/
    ├── mac-timemachine-fix/
    ├── mac-resource-diagnose/
    ├── mac-resource-monitor/
    ├── mac-disk-space/
    ├── mac-icloud-offload/
    ├── mac-remote-offload/
    ├── che-vpn/
    ├── mac-network-test/
    └── mac-trackpad-test/
```

要一次拿到整個系列的原始碼：

```bash
git clone https://github.com/MacHelpdesk/mac-helpdesk.git
cd mac-helpdesk
scripts/clone-tools.sh
```

每個工具 repo 用同一個形狀：根目錄放說明、測試與原始碼，`plugin/` 放被安裝進 Claude Code 的部分。

## 你自己的資料放哪裡

這些工具量到的和設定的，都是你的環境：位址、網段、Wi-Fi 名稱、裝置序號、量測的時間地點。公開的 repo 只放方法與工具，不放這些。

你自己的設定與紀錄放在 `~/.config/<工具>/`，例如 `~/.config/mac-printer/`，不放在任何 repo 的資料夾裡。想留修改紀錄，就在那個資料夾 `git init`，只留在本機就好；紀錄重做不出來、丟了會可惜時，才推到你個人的 private repo。

回報問題時，先把位址換成 `192.0.2.x` 這類範例位址，拿掉 Wi-Fi 名稱與序號。

## 回報問題

問題回報到對應工具的 repo。跨工具的事（共同規則、marketplace 索引）回報到這裡。

## License

MIT
