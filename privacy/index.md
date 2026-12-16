---
title: YuanBao NetScope Privacy Policy
---

# YuanBao NetScope · Privacy Policy

[简体中文](#zh-hans) · [繁體中文](#zh-hant) · [English](#en) · [日本語](#ja) · [한국어](#ko)

Effective date: 2026-12-16

---

<a id="zh-hans"></a>

## 简体中文 · 元宝网络体检隐私政策

**概述**：元宝网络体检（YuanBao NetScope，下称“本应用”）是一款在本机运行的网络诊断工具。本应用不需要注册账号，不收集、不上传任何个人数据，不包含广告、统计分析或任何第三方 SDK。

**本机保存的数据**
- 体检历史、设置和自定义检测端点只保存在你设备上的本应用容器（含 App Group 共享容器）中，不会上传到我们或任何云端。
- macOS 开启 Pro 菜单栏心跳后，断网时间线保存在本机，最多保留 7 天。每次心跳记录外网与本地网关是否可达、延迟、Wi‑Fi 信号强度、系统代理是否开启和网卡名称，不含任何 IP 地址。
- iOS 小组件读取本机保存的体检历史，只显示最近一次结果（地址已打码），不联网。
- 你可以在“历史与报告”中删除单条记录或清空全部历史；卸载本应用会删除全部数据。
- 导出报告只在你主动选择复制或导出时生成，保存位置由你决定。导出前可开启“掩码脱敏”，隐藏地址的后半部分。

**体检时会联系的外部服务**

运行体检时，本应用直接向下列公开服务发送标准网络请求，以测量连通性、耗时和出口信息。与访问任何网站一样，这些服务会看到你的 IP 地址和请求的基本信息，并按其各自的隐私政策处理。本应用不会向它们发送任何账号、设备标识或个人资料。

| 用途 | 服务方 | 发送内容 |
|---|---|---|
| HTTP 连通性与出口观测（每次体检） | Cloudflare（`www.cloudflare.com`、`1.1.1.1`、`2606:4700:4700::1111`、`2606:4700:4700::1001`）、Apple（`captive.apple.com`） | 标准 HTTPS 请求 |
| AI 服务可用性（每次体检） | OpenAI（`chatgpt.com`）、Anthropic（`claude.ai`）、Google（`gemini.google.com`） | 不含任何账号信息的标准 HTTPS 请求 |
| DNS 解析比对 | 每次体检：Cloudflare（`1.1.1.1`）；Pro 另加 Google（`8.8.8.8`）、Quad9（`9.9.9.9`） | 要解析的域名，默认 `www.apple.com` |
| UDP 反射地址检测 | 每次体检：Cloudflare（`stun.cloudflare.com`）；Pro 另加 Google（`stun.l.google.com`） | 标准 STUN 绑定请求 |
| 中国大陆参考目标（仅在设置中开启后） | 百度（`www.baidu.com`）；Pro 另加阿里云公共 DNS（`223.5.5.5`）、腾讯 DNSPod（`1.12.12.12`） | 标准 HTTPS 请求；要解析的域名 |
| “服务”页检查（仅在你点“检查”时） | AI 服务：`chatgpt.com`、`api.openai.com`、`claude.ai`、`api.anthropic.com`、`gemini.google.com`、`generativelanguage.googleapis.com`；Apple 服务：`www.icloud.com`、`apps.apple.com`、`courier.push.apple.com`（5223）、`updates.cdn-apple.com`；开发者（Pro）：`github.com`、`api.github.com`、`raw.githubusercontent.com`、`registry.npmjs.org`、`pypi.org`、`registry-1.docker.io`、`formulae.brew.sh`；会议与游戏（Pro）：`zoom.us`、`meet.google.com`、`teams.microsoft.com`、`discord.com`，另向 `stun.cloudflare.com` 连续发送约 20 次 STUN 请求 | 不含任何账号信息的标准 HTTPS 请求或 TCP 连接；STUN 绑定请求 |
| 单域名检查（工具箱和快捷指令“检查网站”，仅在你发起时） | 你输入的网站本身；DNS：Cloudflare（Pro 另加 Google、Quad9，开启中国大陆参考后再加阿里云公共 DNS、腾讯 DNSPod）；参考出口：Cloudflare（`www.cloudflare.com`） | 对该网站的标准 HTTPS 请求；要解析的域名 |
| 带载延迟测试（Pro，仅在你点“开始测试”时） | Cloudflare（`speed.cloudflare.com`），或你在设置中填写的测试服务器 | 下载和上传测试数据，合计最多约 200 MB（开始前会显示上限） |
| macOS 菜单栏延迟检测（所有版本在应用启动、系统唤醒、手动刷新和更改心跳设置时各检测一次；Pro 可开启定时心跳）、连续采样（Pro） | Apple（`captive.apple.com:443`）；菜单栏检测失败时再连接 Cloudflare（`www.cloudflare.com:443`）确认 | 仅建立 TCP 连接以测量延迟 |
| 自定义检测端点（Pro） | 你自行添加的地址 | 标准 HTTPS 或 STUN 请求 |

请注意：在单域名检查或快捷指令中输入的网站，其域名会发送给上表中的公共 DNS 服务，本机还会直接访问该网站。请勿输入不希望被外部服务看到的内部域名。

**局域网访问**：本应用只在以下四种情况下访问本地网络，不会扫描或枚举局域网中的其他设备。① 每次体检向你当前网络的路由器（默认网关）发送一次 ICMP 回显请求，没有回应时在同一网卡上尝试与网关的 TCP 53、80、443 端口建立连接，用来区分问题出在本地网络还是外网。② macOS 开启 Pro 菜单栏心跳后，按你设置的间隔对网关重复上述检测，用于记录断网时间线。③ 本地端口检测只连接本机回环地址（`127.0.0.0/8` 中的地址如 `127.0.0.1`、`::1`、`localhost`）。④ 你自己指定的目标（自定义检测端点、带载测试服务器、单域名检查的网站）如果指向或解析到局域网地址，本应用会按你的要求连接它们。iOS 会因此请求“本地网络”权限；拒绝后网关检测显示为“本地网络权限未授权，未检测”，其他检测不受影响。

**Wi‑Fi 信息（macOS）**：体检和菜单栏心跳会通过系统接口读取当前 Wi‑Fi 的信号强度、噪声、信道和速率，只用于本机诊断和你主动导出的报告。本应用不读取 Wi‑Fi 名称（SSID / BSSID），也不使用定位。

需要网页认证时，只有在你点击“打开登录页”后，才会用浏览器打开 `http://captive.apple.com`，由当前网络跳转到它的登录页面。

**快捷指令、小组件与控制中心**：均在本机运行，结果不经过任何服务器。

**购买**：Pro 终身版通过 Apple App Store 购买，付款由 Apple 处理，我们无法获得你的付款信息。本应用只在本机通过 StoreKit 校验购买凭证。

**通知**：仅在你开启 macOS 断网提醒时发送本机通知，不经过任何服务器。

**儿童隐私**：本应用不收集任何人的个人信息，包括儿童。

**政策变更**：如有变更，将更新本页面及生效日期。

**联系我们**：<https://github.com/zhangbo319/NetScope/issues>

---

<a id="zh-hant"></a>

## 繁體中文 · 元寶網路體檢隱私權政策

**概述**：元寶網路體檢（YuanBao NetScope，下稱「本應用」）是在本機執行的網路診斷工具。本應用無需註冊帳號，不蒐集、不上傳任何個人資料，不含廣告、統計分析或任何第三方 SDK。

**本機儲存的資料**
- 體檢歷史、設定與自訂檢測端點僅儲存在你裝置上的本應用容器（含 App Group 共享容器），不會上傳給我們或任何雲端。
- macOS 開啟 Pro 選單列心跳後，斷網時間軸儲存在本機，最多保留 7 天。每次心跳記錄外網與本地閘道是否可達、延遲、Wi‑Fi 訊號強度、系統代理是否開啟與網卡名稱，不含任何 IP 位址。
- iOS 小工具讀取本機儲存的體檢歷史，只顯示最近一次結果（位址已遮罩），不連網。
- 你可以在「歷史與報告」中刪除單筆紀錄或清除全部歷史；移除本應用會刪除全部資料。
- 匯出報告僅在你主動選擇複製或匯出時產生，儲存位置由你決定。匯出前可開啟「遮罩」，隱藏位址的後半部分。

**體檢時會連線的外部服務**

執行體檢時，本應用直接向下列公開服務傳送標準網路請求，以量測連通性、耗時與出口資訊。與瀏覽任何網站相同，這些服務會看到你的 IP 位址與請求的基本資訊，並依其各自的隱私權政策處理。本應用不會向它們傳送任何帳號、裝置識別碼或個人資料。

| 用途 | 服務方 | 傳送內容 |
|---|---|---|
| HTTP 連通性與出口觀測（每次體檢） | Cloudflare（`www.cloudflare.com`、`1.1.1.1`、`2606:4700:4700::1111`、`2606:4700:4700::1001`）、Apple（`captive.apple.com`） | 標準 HTTPS 請求 |
| AI 服務可用性（每次體檢） | OpenAI（`chatgpt.com`）、Anthropic（`claude.ai`）、Google（`gemini.google.com`） | 不含任何帳號資訊的標準 HTTPS 請求 |
| DNS 解析比對 | 每次體檢：Cloudflare（`1.1.1.1`）；Pro 另加 Google（`8.8.8.8`）、Quad9（`9.9.9.9`） | 要解析的網域，預設 `www.apple.com` |
| UDP 反射位址檢測 | 每次體檢：Cloudflare（`stun.cloudflare.com`）；Pro 另加 Google（`stun.l.google.com`） | 標準 STUN 繫結請求 |
| 中國大陸參考目標（僅在設定中開啟後） | 百度（`www.baidu.com`）；Pro 另加阿里雲公共 DNS（`223.5.5.5`）、騰訊 DNSPod（`1.12.12.12`） | 標準 HTTPS 請求；要解析的網域 |
| 「服務」頁檢查（僅在你點選「檢查」時） | AI 服務：`chatgpt.com`、`api.openai.com`、`claude.ai`、`api.anthropic.com`、`gemini.google.com`、`generativelanguage.googleapis.com`；Apple 服務：`www.icloud.com`、`apps.apple.com`、`courier.push.apple.com`（5223）、`updates.cdn-apple.com`；開發者（Pro）：`github.com`、`api.github.com`、`raw.githubusercontent.com`、`registry.npmjs.org`、`pypi.org`、`registry-1.docker.io`、`formulae.brew.sh`；會議與遊戲（Pro）：`zoom.us`、`meet.google.com`、`teams.microsoft.com`、`discord.com`，另向 `stun.cloudflare.com` 連續傳送約 20 次 STUN 請求 | 不含任何帳號資訊的標準 HTTPS 請求或 TCP 連線；STUN 繫結請求 |
| 單一網域檢查（工具箱與捷徑「檢查網站」，僅在你發起時） | 你輸入的網站本身；DNS：Cloudflare（Pro 另加 Google、Quad9，開啟中國大陸參考後再加阿里雲公共 DNS、騰訊 DNSPod）；參考出口：Cloudflare（`www.cloudflare.com`） | 對該網站的標準 HTTPS 請求；要解析的網域 |
| 負載延遲測試（Pro，僅在你點選「開始測試」時） | Cloudflare（`speed.cloudflare.com`），或你在設定中填寫的測試伺服器 | 下載與上傳測試資料，合計最多約 200 MB（開始前會顯示上限） |
| macOS 選單列延遲檢測（所有版本在應用程式啟動、系統喚醒、手動重新整理與變更心跳設定時各檢測一次；Pro 可開啟定時心跳）、連續取樣（Pro） | Apple（`captive.apple.com:443`）；選單列檢測失敗時再連線 Cloudflare（`www.cloudflare.com:443`）確認 | 僅建立 TCP 連線以量測延遲 |
| 自訂檢測端點（Pro） | 你自行新增的位址 | 標準 HTTPS 或 STUN 請求 |

請注意：在單一網域檢查或捷徑中輸入的網站，其網域會傳送給上表中的公共 DNS 服務，本機也會直接造訪該網站。請勿輸入不希望被外部服務看到的內部網域。

**區域網路存取**：本應用只在以下四種情況下存取本地網路，不會掃描或列舉區域網路中的其他裝置。① 每次體檢向你目前網路的路由器（預設閘道）傳送一次 ICMP 回應請求，沒有回應時在同一網卡上嘗試與閘道的 TCP 53、80、443 連接埠建立連線，用來區分問題出在本地網路還是外網。② macOS 開啟 Pro 選單列心跳後，按你設定的間隔對閘道重複上述檢測，用於記錄斷網時間軸。③ 本機連接埠檢測只連線本機迴路位址（`127.0.0.0/8` 中的位址如 `127.0.0.1`、`::1`、`localhost`）。④ 你自行指定的目標（自訂檢測端點、負載測試伺服器、單一網域檢查的網站）如果指向或解析到區域網路位址，本應用會依你的要求連線它們。iOS 會因此請求「區域網路」權限；拒絕後閘道檢測顯示為「未授權區域網路權限，未檢測」，其他檢測不受影響。

**Wi‑Fi 資訊（macOS）**：體檢與選單列心跳會透過系統介面讀取目前 Wi‑Fi 的訊號強度、雜訊、頻道與速率，僅用於本機診斷與你主動匯出的報告。本應用不讀取 Wi‑Fi 名稱（SSID / BSSID），也不使用定位。

需要網頁認證時，只有在你點選「開啟登入頁」後，才會用瀏覽器開啟 `http://captive.apple.com`，由目前網路導向它的登入頁面。

**捷徑、小工具與控制中心**：皆在本機執行，結果不經過任何伺服器。

**購買**：Pro 終身版透過 Apple App Store 購買，付款由 Apple 處理，我們無法取得你的付款資訊。本應用僅在本機透過 StoreKit 驗證購買憑證。

**通知**：僅在你開啟 macOS 斷線提醒時傳送本機通知，不經過任何伺服器。

**兒童隱私**：本應用不蒐集任何人的個人資訊，包括兒童。

**政策變更**：如有變更，將更新本頁面及生效日期。

**聯絡我們**：<https://github.com/zhangbo319/NetScope/issues>

---

<a id="en"></a>

## English · YuanBao NetScope Privacy Policy

**Summary**: YuanBao NetScope ("the app") is a network diagnostics tool that runs on your device. It requires no account, does not collect or upload any personal data, and contains no ads, analytics, or third-party SDKs.

**Data stored on your device**
- Check history, settings, and custom endpoints are stored only in the app's container on your device (including its App Group container). They are never uploaded to us or to any cloud service.
- On macOS, when you turn on the Pro menu bar heartbeat, an outage timeline is kept on your Mac for up to 7 days. Each beat records whether the internet and your local gateway responded, latency, Wi‑Fi signal strength, whether a system proxy is on, and the network interface name. It contains no IP addresses.
- The iOS widgets read the check history stored on your device and show only the most recent result (with addresses masked). They don't connect to the network.
- You can delete individual records or clear all history in History & Reports. Deleting the app removes all of its data.
- Reports are created only when you choose to copy or export them, and you decide where they are saved. You can turn on masking before export to hide the second half of each address.

**External services contacted during a check**

When you run a check, the app sends standard network requests directly to the public services below to measure connectivity, timing, and exit information. As with visiting any website, these services can see your IP address and basic request details, and they handle them under their own privacy policies. The app never sends them any account, device identifier, or personal profile.

| Purpose | Operator | What is sent |
|---|---|---|
| HTTP connectivity and exit observation (every check) | Cloudflare (`www.cloudflare.com`, `1.1.1.1`, `2606:4700:4700::1111`, `2606:4700:4700::1001`), Apple (`captive.apple.com`) | Standard HTTPS requests |
| AI service availability (every check) | OpenAI (`chatgpt.com`), Anthropic (`claude.ai`), Google (`gemini.google.com`) | Standard HTTPS requests without any account information |
| DNS comparison | Every check: Cloudflare (`1.1.1.1`); Pro adds Google (`8.8.8.8`) and Quad9 (`9.9.9.9`) | The domain being resolved, `www.apple.com` by default |
| UDP reflexive address check | Every check: Cloudflare (`stun.cloudflare.com`); Pro adds Google (`stun.l.google.com`) | Standard STUN binding requests |
| Mainland China references (only after you turn them on in Settings) | Baidu (`www.baidu.com`); Pro adds Alibaba Cloud Public DNS (`223.5.5.5`) and Tencent DNSPod (`1.12.12.12`) | Standard HTTPS requests; the domain being resolved |
| Services tab (only when you tap Check) | AI services: `chatgpt.com`, `api.openai.com`, `claude.ai`, `api.anthropic.com`, `gemini.google.com`, `generativelanguage.googleapis.com`; Apple services: `www.icloud.com`, `apps.apple.com`, `courier.push.apple.com` (port 5223), `updates.cdn-apple.com`; Developer (Pro): `github.com`, `api.github.com`, `raw.githubusercontent.com`, `registry.npmjs.org`, `pypi.org`, `registry-1.docker.io`, `formulae.brew.sh`; Calls & gaming (Pro): `zoom.us`, `meet.google.com`, `teams.microsoft.com`, `discord.com`, plus about 20 STUN requests to `stun.cloudflare.com` | Standard HTTPS requests or TCP connections without any account information; STUN binding requests |
| Website check (Toolbox and the Check Website shortcut, only when you start it) | The website you enter; DNS: Cloudflare (Pro adds Google and Quad9, plus Alibaba Cloud Public DNS and Tencent DNSPod if mainland China references are on); reference exit: Cloudflare (`www.cloudflare.com`) | A standard HTTPS request to that website; the domain being resolved |
| Latency under load (Pro, only when you tap Start test) | Cloudflare (`speed.cloudflare.com`), or the test server you set in Settings | Download and upload test data, up to about 200 MB in total (the limit is shown before you start) |
| macOS menu bar latency check (every edition checks once at launch, on wake, on manual refresh and when the heartbeat setting changes; Pro can turn on a periodic heartbeat), continuous sampling (Pro) | Apple (`captive.apple.com:443`); if the menu bar check fails, Cloudflare (`www.cloudflare.com:443`) to confirm | A TCP connection only, to measure latency |
| Custom endpoints (Pro) | Addresses you add yourself | Standard HTTPS or STUN requests |

Note: when you check a website in the Toolbox or with Shortcuts, its domain is sent to the public DNS services listed above, and your device also opens the website directly. Do not enter internal domain names that you do not want external services to see.

**Local network access**: The app reaches your local network only in the four cases below, and never scans or enumerates other devices on it. (1) Each check sends one ICMP echo request to the router of your current network (the default gateway); if it doesn't answer, the app tries TCP connections to the gateway's ports 53, 80 and 443 on the same interface. This tells local network problems apart from internet problems. (2) On macOS with the Pro menu bar heartbeat on, the same gateway check repeats at the interval you set, to record the outage timeline. (3) Local port checks connect only to loopback addresses (addresses in `127.0.0.0/8` such as `127.0.0.1`, plus `::1` and `localhost`). (4) Targets you specify yourself — custom endpoints, the load test server, or a website in the single-domain check — are contacted as you ask, even if they point or resolve to a local address. On iOS this asks for Local Network permission; if you decline, the gateway check is marked as not tested and other checks are unaffected.

**Wi‑Fi information (macOS)**: Checks and the menu bar heartbeat read the current Wi‑Fi signal strength, noise, channel, and rate through system interfaces, used only for on-device diagnosis and reports you choose to export. The app does not read the Wi‑Fi network name (SSID / BSSID) and does not use location.

When a network requires sign-in, `http://captive.apple.com` opens in your browser only after you tap "Open Sign-in Page", and the network then redirects it to its own sign-in page.

**Shortcuts, widgets, and Control Center**: All run on your device; results never pass through any server.

**Purchases**: NetScope Pro (Lifetime) is purchased through the Apple App Store. Payment is handled by Apple, and we never receive your payment information. The app verifies purchases locally with StoreKit.

**Notifications**: Local notifications are sent only if you turn on offline alerts on macOS. They never pass through any server.

**Children's privacy**: The app does not collect personal information from anyone, including children.

**Changes**: Any changes will be posted on this page with an updated effective date.

**Contact**: <https://github.com/zhangbo319/NetScope/issues>

---

<a id="ja"></a>

## 日本語 · 元宝ネット診断 プライバシーポリシー

**概要**：元宝ネット診断（YuanBao NetScope、以下「本アプリ」）は、お使いのデバイス上で動作するネットワーク診断ツールです。アカウント登録は不要で、個人データの収集やアップロードは一切行いません。広告、分析ツール、サードパーティ SDK も含みません。

**デバイスに保存されるデータ**
- 診断履歴、設定、カスタム検査エンドポイントは、デバイス上の本アプリのコンテナ（App Group 共有コンテナを含む）にのみ保存され、当方やクラウドにアップロードされることはありません。
- macOS で Pro のメニューバー・ハートビートをオンにすると、切断タイムラインを Mac に最大 7 日間保存します。各ハートビートで、インターネットとローカルゲートウェイの応答の有無、遅延、Wi‑Fi の信号強度、システムプロキシのオン／オフ、ネットワークインターフェイス名を記録します。IP アドレスは含みません。
- iOS のウィジェットはデバイスに保存された診断履歴を読み取り、直近の結果だけを（アドレスを伏せて）表示します。通信は行いません。
- 「履歴とレポート」で個別の記録の削除や全履歴の消去ができます。本アプリを削除するとすべてのデータが削除されます。
- レポートは、あなたがコピーまたは書き出しを選んだときにのみ作成され、保存先はあなたが決めます。書き出し前に「マスク」をオンにすると、アドレスの後半を隠せます。

**診断時に接続する外部サービス**

診断を実行すると、本アプリは接続性、所要時間、出口情報を測定するため、以下の公開サービスに標準的なネットワークリクエストを直接送信します。一般的な Web サイトの閲覧と同様に、これらのサービスはあなたの IP アドレスとリクエストの基本情報を把握し、各社のプライバシーポリシーに従って取り扱います。本アプリがアカウント、デバイス識別子、個人プロフィールを送信することはありません。

| 目的 | 提供元 | 送信内容 |
|---|---|---|
| HTTP 接続性と出口の観測（毎回の診断） | Cloudflare（`www.cloudflare.com`、`1.1.1.1`、`2606:4700:4700::1111`、`2606:4700:4700::1001`）、Apple（`captive.apple.com`） | 標準的な HTTPS リクエスト |
| AI サービスの利用可否（毎回の診断） | OpenAI（`chatgpt.com`）、Anthropic（`claude.ai`）、Google（`gemini.google.com`） | アカウント情報を含まない標準的な HTTPS リクエスト |
| DNS 解決の比較 | 毎回の診断：Cloudflare（`1.1.1.1`）。Pro では Google（`8.8.8.8`）、Quad9（`9.9.9.9`）も追加 | 解決するドメイン名（既定は `www.apple.com`） |
| UDP 反射アドレス検査 | 毎回の診断：Cloudflare（`stun.cloudflare.com`）。Pro では Google（`stun.l.google.com`）も追加 | 標準的な STUN バインディングリクエスト |
| 中国本土の参考先（設定でオンにした場合のみ） | Baidu（`www.baidu.com`）。Pro では Alibaba Cloud Public DNS（`223.5.5.5`）、Tencent DNSPod（`1.12.12.12`）も追加 | 標準的な HTTPS リクエスト、解決するドメイン名 |
| 「サービス」タブの確認（「確認」をタップしたときのみ） | AI サービス：`chatgpt.com`、`api.openai.com`、`claude.ai`、`api.anthropic.com`、`gemini.google.com`、`generativelanguage.googleapis.com`。Apple サービス：`www.icloud.com`、`apps.apple.com`、`courier.push.apple.com`（ポート 5223）、`updates.cdn-apple.com`。開発者（Pro）：`github.com`、`api.github.com`、`raw.githubusercontent.com`、`registry.npmjs.org`、`pypi.org`、`registry-1.docker.io`、`formulae.brew.sh`。会議とゲーム（Pro）：`zoom.us`、`meet.google.com`、`teams.microsoft.com`、`discord.com`、および `stun.cloudflare.com` への約 20 回の STUN リクエスト | アカウント情報を含まない標準的な HTTPS リクエストまたは TCP 接続、STUN バインディングリクエスト |
| サイト診断（ツールボックスとショートカット「サイトを診断」、あなたが開始したときのみ） | 入力したサイト自体。DNS：Cloudflare（Pro では Google、Quad9、中国本土の参考先がオンなら Alibaba Cloud Public DNS、Tencent DNSPod も追加）。参考出口：Cloudflare（`www.cloudflare.com`） | そのサイトへの標準的な HTTPS リクエスト、解決するドメイン名 |
| 負荷時の遅延テスト（Pro、「テスト開始」をタップしたときのみ） | Cloudflare（`speed.cloudflare.com`）、または設定で指定したテストサーバー | ダウンロードとアップロードのテストデータ（合計最大約 200 MB。開始前に上限を表示） |
| macOS メニューバーの遅延検査（全エディションで起動時、スリープ解除時、手動更新時、ハートビート設定の変更時に 1 回ずつ。Pro では定期ハートビートを有効にできます）、連続サンプリング（Pro） | Apple（`captive.apple.com:443`）。メニューバーの検査に失敗した場合は確認のため Cloudflare（`www.cloudflare.com:443`） | 遅延測定のための TCP 接続のみ |
| カスタム検査エンドポイント（Pro） | あなたが追加したアドレス | 標準的な HTTPS または STUN リクエスト |

ご注意：サイト診断やショートカットで入力したサイトのドメインは、上表の公開 DNS サービスに送信され、デバイスからそのサイトにも直接アクセスします。外部サービスに知られたくない社内ドメインなどは入力しないでください。

**ローカルネットワークへのアクセス**：本アプリがローカルネットワークにアクセスするのは次の 4 つの場合だけで、ネットワーク上の他のデバイスをスキャンしたり列挙したりすることはありません。① 毎回の診断で、現在のネットワークのルーター（デフォルトゲートウェイ）に ICMP エコー要求を 1 回送信し、応答がなければ同じインターフェイスでゲートウェイの TCP 53・80・443 番ポートへの接続を試み、問題がローカルネットワークとインターネットのどちらにあるかを見分けます。② macOS で Pro のメニューバー定期チェックをオンにすると、設定した間隔でゲートウェイに同じ確認を繰り返し、切断タイムラインを記録します。③ ローカルポート検査はループバックアドレス（`127.0.0.1` などの `127.0.0.0/8`、`::1`、`localhost`）にのみ接続します。④ ユーザーが自分で指定した対象（カスタム診断先、負荷テストサーバー、単一ドメイン確認の Web サイト）がローカルアドレスを指す、またはローカルアドレスに解決される場合は、指定どおりに接続します。iOS ではこのため「ローカルネットワーク」の許可を求めます。許可しない場合、ゲートウェイの検査は「未確認」と表示され、他の検査には影響しません。

**Wi‑Fi 情報（macOS）**：診断とメニューバー・ハートビートでは、システムのインターフェイスを通じて現在の Wi‑Fi の信号強度、ノイズ、チャンネル、通信速度を読み取り、デバイス上の診断とあなたが書き出したレポートにのみ使用します。Wi‑Fi のネットワーク名（SSID／BSSID）は読み取らず、位置情報も使用しません。

Web 認証が必要なネットワークでは、「ログインページを開く」をタップしたときにだけブラウザで `http://captive.apple.com` を開き、ネットワークがそのログインページへ転送します。

**ショートカット、ウィジェット、コントロールセンター**：すべてデバイス上で動作し、結果がサーバーを経由することはありません。

**購入**：Pro 買い切り版は Apple App Store を通じて購入され、支払いは Apple が処理します。当方が支払い情報を受け取ることはありません。本アプリは StoreKit により購入をデバイス上で検証します。

**通知**：macOS でオフライン通知をオンにした場合にのみローカル通知を送信し、サーバーを経由しません。

**子どものプライバシー**：本アプリは、子どもを含むいかなる人の個人情報も収集しません。

**ポリシーの変更**：変更がある場合は、本ページと施行日を更新します。

**お問い合わせ**：<https://github.com/zhangbo319/NetScope/issues>

---

<a id="ko"></a>

## 한국어 · 위안바오 넷스코프 개인정보 처리방침

**개요**: 위안바오 넷스코프(YuanBao NetScope, 이하 "본 앱")는 사용자의 기기에서 실행되는 네트워크 진단 도구입니다. 계정 가입이 필요 없으며, 어떠한 개인 데이터도 수집하거나 업로드하지 않습니다. 광고, 분석 도구, 타사 SDK도 포함하지 않습니다.

**기기에 저장되는 데이터**
- 진단 기록, 설정, 사용자 지정 검사 엔드포인트는 기기의 본 앱 컨테이너(App Group 공유 컨테이너 포함)에만 저장되며, 당사나 클라우드로 업로드되지 않습니다.
- macOS에서 Pro 메뉴 막대 하트비트를 켜면 연결 끊김 타임라인을 Mac에 최대 7일간 보관합니다. 하트비트마다 인터넷과 로컬 게이트웨이의 응답 여부, 지연, Wi‑Fi 신호 세기, 시스템 프록시 사용 여부, 네트워크 인터페이스 이름을 기록하며 IP 주소는 포함하지 않습니다.
- iOS 위젯은 기기에 저장된 진단 기록을 읽어 가장 최근 결과만(주소를 가린 채) 표시하며, 네트워크에 연결하지 않습니다.
- "기록 및 보고서"에서 개별 기록을 삭제하거나 전체 기록을 지울 수 있습니다. 본 앱을 삭제하면 모든 데이터가 삭제됩니다.
- 보고서는 사용자가 복사 또는 내보내기를 선택할 때만 생성되며, 저장 위치는 사용자가 정합니다. 내보내기 전에 "마스킹"을 켜면 주소의 뒷부분을 가릴 수 있습니다.

**진단 시 연결하는 외부 서비스**

진단을 실행하면 본 앱은 연결성, 소요 시간, 출구 정보를 측정하기 위해 아래 공개 서비스에 표준 네트워크 요청을 직접 보냅니다. 일반 웹사이트 방문과 마찬가지로 이 서비스들은 사용자의 IP 주소와 요청의 기본 정보를 확인할 수 있으며, 각자의 개인정보 처리방침에 따라 처리합니다. 본 앱은 계정, 기기 식별자, 개인 프로필을 전송하지 않습니다.

| 용도 | 제공자 | 전송 내용 |
|---|---|---|
| HTTP 연결성 및 출구 관측(매 진단) | Cloudflare(`www.cloudflare.com`, `1.1.1.1`, `2606:4700:4700::1111`, `2606:4700:4700::1001`), Apple(`captive.apple.com`) | 표준 HTTPS 요청 |
| AI 서비스 이용 가능 여부(매 진단) | OpenAI(`chatgpt.com`), Anthropic(`claude.ai`), Google(`gemini.google.com`) | 계정 정보가 없는 표준 HTTPS 요청 |
| DNS 비교 | 매 진단: Cloudflare(`1.1.1.1`). Pro는 Google(`8.8.8.8`), Quad9(`9.9.9.9`) 추가 | 조회할 도메인(기본값 `www.apple.com`) |
| UDP 반사 주소 검사 | 매 진단: Cloudflare(`stun.cloudflare.com`). Pro는 Google(`stun.l.google.com`) 추가 | 표준 STUN 바인딩 요청 |
| 중국 본토 참고 대상(설정에서 켠 경우에만) | Baidu(`www.baidu.com`). Pro는 Alibaba Cloud Public DNS(`223.5.5.5`), Tencent DNSPod(`1.12.12.12`) 추가 | 표준 HTTPS 요청, 조회할 도메인 |
| "서비스" 탭 확인("확인"을 누를 때만) | AI 서비스: `chatgpt.com`, `api.openai.com`, `claude.ai`, `api.anthropic.com`, `gemini.google.com`, `generativelanguage.googleapis.com`. Apple 서비스: `www.icloud.com`, `apps.apple.com`, `courier.push.apple.com`(포트 5223), `updates.cdn-apple.com`. 개발자(Pro): `github.com`, `api.github.com`, `raw.githubusercontent.com`, `registry.npmjs.org`, `pypi.org`, `registry-1.docker.io`, `formulae.brew.sh`. 회의와 게임(Pro): `zoom.us`, `meet.google.com`, `teams.microsoft.com`, `discord.com`, 그리고 `stun.cloudflare.com`으로 약 20회의 STUN 요청 | 계정 정보가 없는 표준 HTTPS 요청 또는 TCP 연결, STUN 바인딩 요청 |
| 사이트 점검(도구 상자와 단축어 "사이트 점검", 사용자가 시작할 때만) | 입력한 사이트 자체. DNS: Cloudflare(Pro는 Google, Quad9, 중국 본토 참고 대상을 켜면 Alibaba Cloud Public DNS, Tencent DNSPod 추가). 참고 출구: Cloudflare(`www.cloudflare.com`) | 해당 사이트로의 표준 HTTPS 요청, 조회할 도메인 |
| 부하 지연 테스트(Pro, "테스트 시작"을 누를 때만) | Cloudflare(`speed.cloudflare.com`) 또는 설정에서 지정한 테스트 서버 | 다운로드·업로드 테스트 데이터, 합계 최대 약 200 MB(시작 전에 상한 표시) |
| macOS 메뉴 막대 지연 검사(모든 버전에서 앱 시작, 잠자기 해제, 수동 새로 고침, 하트비트 설정 변경 시 한 번씩 검사. Pro는 주기적 하트비트를 켤 수 있음), 연속 샘플링(Pro) | Apple(`captive.apple.com:443`). 메뉴 막대 검사가 실패하면 확인을 위해 Cloudflare(`www.cloudflare.com:443`) | 지연 측정을 위한 TCP 연결만 |
| 사용자 지정 검사 엔드포인트(Pro) | 사용자가 직접 추가한 주소 | 표준 HTTPS 또는 STUN 요청 |

참고: 사이트 점검이나 단축어에서 입력한 사이트의 도메인은 위 표의 공개 DNS 서비스로 전송되며, 기기가 해당 사이트에도 직접 접속합니다. 외부 서비스에 노출되기를 원하지 않는 내부 도메인은 입력하지 마십시오.

**로컬 네트워크 접근**: 본 앱은 다음 네 가지 경우에만 로컬 네트워크에 접근하며, 네트워크의 다른 기기를 스캔하거나 나열하지 않습니다. ① 매 진단마다 현재 네트워크의 공유기(기본 게이트웨이)에 ICMP 에코 요청을 한 번 보내고, 응답이 없으면 같은 인터페이스에서 게이트웨이의 TCP 53·80·443 포트로 연결을 시도해 문제가 로컬 네트워크와 인터넷 중 어디에 있는지 구분합니다. ② macOS에서 Pro 메뉴 막대 주기 점검을 켜면 설정한 간격마다 게이트웨이에 같은 검사를 반복해 연결 끊김 타임라인을 기록합니다. ③ 로컬 포트 검사는 루프백 주소(`127.0.0.1` 등 `127.0.0.0/8`, `::1`, `localhost`)에만 연결합니다. ④ 사용자가 직접 지정한 대상(사용자 지정 진단 대상, 부하 테스트 서버, 단일 도메인 확인의 웹사이트)이 로컬 주소를 가리키거나 로컬 주소로 해석되면 요청대로 연결합니다. 이 때문에 iOS는 "로컬 네트워크" 권한을 요청하며, 거부하면 게이트웨이 검사는 "확인 안 함"으로 표시되고 다른 검사에는 영향이 없습니다.

**Wi‑Fi 정보(macOS)**: 진단과 메뉴 막대 하트비트는 시스템 인터페이스로 현재 Wi‑Fi의 신호 세기, 잡음, 채널, 전송 속도를 읽으며, 기기 내 진단과 사용자가 내보낸 보고서에만 사용합니다. Wi‑Fi 네트워크 이름(SSID / BSSID)은 읽지 않으며 위치 정보도 사용하지 않습니다.

웹 인증이 필요한 네트워크에서는 "로그인 페이지 열기"를 눌렀을 때만 브라우저에서 `http://captive.apple.com`을 열고, 네트워크가 해당 로그인 페이지로 연결합니다.

**단축어, 위젯, 제어 센터**: 모두 기기에서 실행되며, 결과는 어떤 서버도 거치지 않습니다.

**구매**: Pro 평생 이용권은 Apple App Store를 통해 구매하며, 결제는 Apple이 처리합니다. 당사는 결제 정보를 받지 않습니다. 본 앱은 StoreKit으로 기기에서 구매를 확인합니다.

**알림**: macOS에서 오프라인 알림을 켠 경우에만 로컬 알림을 보내며, 서버를 거치지 않습니다.

**아동 개인정보**: 본 앱은 아동을 포함한 누구의 개인정보도 수집하지 않습니다.

**방침 변경**: 변경 사항이 있으면 이 페이지와 시행일을 업데이트합니다.

**문의**: <https://github.com/zhangbo319/NetScope/issues>
