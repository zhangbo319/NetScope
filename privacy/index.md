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
- 你可以在“历史与报告”中删除单条记录或清空全部历史；卸载本应用会删除全部数据。
- 导出报告只在你主动选择复制或导出时生成，保存位置由你决定。导出前可开启“掩码脱敏”，隐藏地址的后半部分。

**体检时会联系的外部服务**

运行体检时，本应用直接向下列公开服务发送标准网络请求，以测量连通性、耗时和出口信息。与访问任何网站一样，这些服务会看到你的 IP 地址和请求的基本信息，并按其各自的隐私政策处理。本应用不会向它们发送任何账号、设备标识或个人资料。

| 用途 | 服务方 | 发送内容 |
|---|---|---|
| HTTP 连通性与出口观测 | Cloudflare（`www.cloudflare.com`、`1.1.1.1`、`2606:4700:4700::1111`、`2606:4700:4700::1001`）、Apple（`captive.apple.com`）、百度（`www.baidu.com`） | 标准 HTTPS 请求 |
| 多源 DNS 解析比对（Pro） | 阿里云公共 DNS（`223.5.5.5`）、腾讯 DNSPod（`1.12.12.12`）、Cloudflare（`1.1.1.1`）、Quad9（`9.9.9.9`） | 要解析的域名：默认 `www.apple.com`，以及你在工具箱中输入的域名 |
| UDP 反射地址检测（Pro） | Cloudflare（`stun.cloudflare.com`）、Google（`stun.l.google.com`） | 标准 STUN 绑定请求 |
| macOS 菜单栏延迟检测（所有版本在应用启动、系统唤醒、手动刷新和更改心跳设置时各检测一次；Pro 可开启定时心跳）、连续采样（Pro） | Apple（`captive.apple.com:443`）；菜单栏检测失败时再连接 Cloudflare（`www.cloudflare.com:443`）确认 | 仅建立 TCP 连接以测量延迟 |
| 自定义检测端点（Pro） | 你自行添加的地址 | 标准 HTTPS 或 STUN 请求 |

请注意：在工具箱中输入的域名会发送给上表中的公共 DNS 服务。请勿输入不希望被外部服务看到的内部域名。

本地端口检测只连接本机回环地址（`127.0.0.0/8` 中的地址如 `127.0.0.1`、`::1`、`localhost`），不会访问局域网中的其他设备。

需要网页认证时，只有在你点击“打开登录页”后，才会用浏览器打开 `http://captive.apple.com`，由当前网络跳转到它的登录页面。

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
- 你可以在「歷史與報告」中刪除單筆紀錄或清除全部歷史；移除本應用會刪除全部資料。
- 匯出報告僅在你主動選擇複製或匯出時產生，儲存位置由你決定。匯出前可開啟「遮罩」，隱藏位址的後半部分。

**體檢時會連線的外部服務**

執行體檢時，本應用直接向下列公開服務傳送標準網路請求，以量測連通性、耗時與出口資訊。與瀏覽任何網站相同，這些服務會看到你的 IP 位址與請求的基本資訊，並依其各自的隱私權政策處理。本應用不會向它們傳送任何帳號、裝置識別碼或個人資料。

| 用途 | 服務方 | 傳送內容 |
|---|---|---|
| HTTP 連通性與出口觀測 | Cloudflare（`www.cloudflare.com`、`1.1.1.1`、`2606:4700:4700::1111`、`2606:4700:4700::1001`）、Apple（`captive.apple.com`）、百度（`www.baidu.com`） | 標準 HTTPS 請求 |
| 多來源 DNS 解析比對（Pro） | 阿里雲公共 DNS（`223.5.5.5`）、騰訊 DNSPod（`1.12.12.12`）、Cloudflare（`1.1.1.1`）、Quad9（`9.9.9.9`） | 要解析的網域：預設 `www.apple.com`，以及你在工具箱中輸入的網域 |
| UDP 反射位址檢測（Pro） | Cloudflare（`stun.cloudflare.com`）、Google（`stun.l.google.com`） | 標準 STUN 繫結請求 |
| macOS 選單列延遲檢測（所有版本在應用程式啟動、系統喚醒、手動重新整理與變更心跳設定時各檢測一次；Pro 可開啟定時心跳）、連續取樣（Pro） | Apple（`captive.apple.com:443`）；選單列檢測失敗時再連線 Cloudflare（`www.cloudflare.com:443`）確認 | 僅建立 TCP 連線以量測延遲 |
| 自訂檢測端點（Pro） | 你自行新增的位址 | 標準 HTTPS 或 STUN 請求 |

請注意：在工具箱中輸入的網域會傳送給上表中的公共 DNS 服務。請勿輸入不希望被外部服務看到的內部網域。

本機連接埠檢測只連線本機迴路位址（`127.0.0.0/8` 中的位址如 `127.0.0.1`、`::1`、`localhost`），不會存取區域網路中的其他裝置。

需要網頁認證時，只有在你點選「開啟登入頁」後，才會用瀏覽器開啟 `http://captive.apple.com`，由目前網路導向它的登入頁面。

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
- You can delete individual records or clear all history in History & Reports. Deleting the app removes all of its data.
- Reports are created only when you choose to copy or export them, and you decide where they are saved. You can turn on masking before export to hide the second half of each address.

**External services contacted during a check**

When you run a check, the app sends standard network requests directly to the public services below to measure connectivity, timing, and exit information. As with visiting any website, these services can see your IP address and basic request details, and they handle them under their own privacy policies. The app never sends them any account, device identifier, or personal profile.

| Purpose | Operator | What is sent |
|---|---|---|
| HTTP connectivity and exit observation | Cloudflare (`www.cloudflare.com`, `1.1.1.1`, `2606:4700:4700::1111`, `2606:4700:4700::1001`), Apple (`captive.apple.com`), Baidu (`www.baidu.com`) | Standard HTTPS requests |
| Multi-source DNS comparison (Pro) | Alibaba Cloud Public DNS (`223.5.5.5`), Tencent DNSPod (`1.12.12.12`), Cloudflare (`1.1.1.1`), Quad9 (`9.9.9.9`) | The domain being resolved: `www.apple.com` by default, plus any domain you enter in the Toolbox |
| UDP reflexive address check (Pro) | Cloudflare (`stun.cloudflare.com`), Google (`stun.l.google.com`) | Standard STUN binding requests |
| macOS menu bar latency check (every edition checks once at launch, on wake, on manual refresh and when the heartbeat setting changes; Pro can turn on a periodic heartbeat), continuous sampling (Pro) | Apple (`captive.apple.com:443`); if the menu bar check fails, Cloudflare (`www.cloudflare.com:443`) to confirm | A TCP connection only, to measure latency |
| Custom endpoints (Pro) | Addresses you add yourself | Standard HTTPS or STUN requests |

Note: domains you enter in the Toolbox are sent to the public DNS services listed above. Do not enter internal domain names that you do not want external services to see.

Local port checks connect only to loopback addresses (addresses in `127.0.0.0/8` such as `127.0.0.1`, plus `::1` and `localhost`) and never reach other devices on your local network.

When a network requires sign-in, `http://captive.apple.com` opens in your browser only after you tap "Open Sign-in Page", and the network then redirects it to its own sign-in page.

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
- 「履歴とレポート」で個別の記録の削除や全履歴の消去ができます。本アプリを削除するとすべてのデータが削除されます。
- レポートは、あなたがコピーまたは書き出しを選んだときにのみ作成され、保存先はあなたが決めます。書き出し前に「マスク」をオンにすると、アドレスの後半を隠せます。

**診断時に接続する外部サービス**

診断を実行すると、本アプリは接続性、所要時間、出口情報を測定するため、以下の公開サービスに標準的なネットワークリクエストを直接送信します。一般的な Web サイトの閲覧と同様に、これらのサービスはあなたの IP アドレスとリクエストの基本情報を把握し、各社のプライバシーポリシーに従って取り扱います。本アプリがアカウント、デバイス識別子、個人プロフィールを送信することはありません。

| 目的 | 提供元 | 送信内容 |
|---|---|---|
| HTTP 接続性と出口の観測 | Cloudflare（`www.cloudflare.com`、`1.1.1.1`、`2606:4700:4700::1111`、`2606:4700:4700::1001`）、Apple（`captive.apple.com`）、Baidu（`www.baidu.com`） | 標準的な HTTPS リクエスト |
| 複数ソースの DNS 解決比較（Pro） | Alibaba Cloud Public DNS（`223.5.5.5`）、Tencent DNSPod（`1.12.12.12`）、Cloudflare（`1.1.1.1`）、Quad9（`9.9.9.9`） | 解決するドメイン名：既定は `www.apple.com`、およびツールボックスで入力したドメイン |
| UDP 反射アドレス検査（Pro） | Cloudflare（`stun.cloudflare.com`）、Google（`stun.l.google.com`） | 標準的な STUN バインディングリクエスト |
| macOS メニューバーの遅延検査（全エディションで起動時、スリープ解除時、手動更新時、ハートビート設定の変更時に 1 回ずつ。Pro では定期ハートビートを有効にできます）、連続サンプリング（Pro） | Apple（`captive.apple.com:443`）。メニューバーの検査に失敗した場合は確認のため Cloudflare（`www.cloudflare.com:443`） | 遅延測定のための TCP 接続のみ |
| カスタム検査エンドポイント（Pro） | あなたが追加したアドレス | 標準的な HTTPS または STUN リクエスト |

ご注意：ツールボックスで入力したドメインは、上表の公開 DNS サービスに送信されます。外部サービスに知られたくない社内ドメインなどは入力しないでください。

ローカルポート検査はループバックアドレス（`127.0.0.1` などの `127.0.0.0/8`、`::1`、`localhost`）にのみ接続し、ローカルネットワーク上の他のデバイスにはアクセスしません。

Web 認証が必要なネットワークでは、「ログインページを開く」をタップしたときにだけブラウザで `http://captive.apple.com` を開き、ネットワークがそのログインページへ転送します。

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
- "기록 및 보고서"에서 개별 기록을 삭제하거나 전체 기록을 지울 수 있습니다. 본 앱을 삭제하면 모든 데이터가 삭제됩니다.
- 보고서는 사용자가 복사 또는 내보내기를 선택할 때만 생성되며, 저장 위치는 사용자가 정합니다. 내보내기 전에 "마스킹"을 켜면 주소의 뒷부분을 가릴 수 있습니다.

**진단 시 연결하는 외부 서비스**

진단을 실행하면 본 앱은 연결성, 소요 시간, 출구 정보를 측정하기 위해 아래 공개 서비스에 표준 네트워크 요청을 직접 보냅니다. 일반 웹사이트 방문과 마찬가지로 이 서비스들은 사용자의 IP 주소와 요청의 기본 정보를 확인할 수 있으며, 각자의 개인정보 처리방침에 따라 처리합니다. 본 앱은 계정, 기기 식별자, 개인 프로필을 전송하지 않습니다.

| 용도 | 제공자 | 전송 내용 |
|---|---|---|
| HTTP 연결성 및 출구 관측 | Cloudflare(`www.cloudflare.com`, `1.1.1.1`, `2606:4700:4700::1111`, `2606:4700:4700::1001`), Apple(`captive.apple.com`), Baidu(`www.baidu.com`) | 표준 HTTPS 요청 |
| 다중 소스 DNS 비교(Pro) | Alibaba Cloud Public DNS(`223.5.5.5`), Tencent DNSPod(`1.12.12.12`), Cloudflare(`1.1.1.1`), Quad9(`9.9.9.9`) | 조회할 도메인: 기본값 `www.apple.com` 및 도구 상자에서 입력한 도메인 |
| UDP 반사 주소 검사(Pro) | Cloudflare(`stun.cloudflare.com`), Google(`stun.l.google.com`) | 표준 STUN 바인딩 요청 |
| macOS 메뉴 막대 지연 검사(모든 버전에서 앱 시작, 잠자기 해제, 수동 새로 고침, 하트비트 설정 변경 시 한 번씩 검사. Pro는 주기적 하트비트를 켤 수 있음), 연속 샘플링(Pro) | Apple(`captive.apple.com:443`). 메뉴 막대 검사가 실패하면 확인을 위해 Cloudflare(`www.cloudflare.com:443`) | 지연 측정을 위한 TCP 연결만 |
| 사용자 지정 검사 엔드포인트(Pro) | 사용자가 직접 추가한 주소 | 표준 HTTPS 또는 STUN 요청 |

참고: 도구 상자에서 입력한 도메인은 위 표의 공개 DNS 서비스로 전송됩니다. 외부 서비스에 노출되기를 원하지 않는 내부 도메인은 입력하지 마십시오.

로컬 포트 검사는 루프백 주소(`127.0.0.1` 등 `127.0.0.0/8`, `::1`, `localhost`)에만 연결하며, 로컬 네트워크의 다른 기기에는 접근하지 않습니다.

웹 인증이 필요한 네트워크에서는 "로그인 페이지 열기"를 눌렀을 때만 브라우저에서 `http://captive.apple.com`을 열고, 네트워크가 해당 로그인 페이지로 연결합니다.

**구매**: Pro 평생 이용권은 Apple App Store를 통해 구매하며, 결제는 Apple이 처리합니다. 당사는 결제 정보를 받지 않습니다. 본 앱은 StoreKit으로 기기에서 구매를 확인합니다.

**알림**: macOS에서 오프라인 알림을 켠 경우에만 로컬 알림을 보내며, 서버를 거치지 않습니다.

**아동 개인정보**: 본 앱은 아동을 포함한 누구의 개인정보도 수집하지 않습니다.

**방침 변경**: 변경 사항이 있으면 이 페이지와 시행일을 업데이트합니다.

**문의**: <https://github.com/zhangbo319/NetScope/issues>
