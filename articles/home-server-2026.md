---
title: "自宅サーバ2026"
emoji: "🏠"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["自宅サーバ","Proxmox"]
published: false
---

<!-- TODO: 2026 年のアドベントカレンダーの名前とリンクを追記する -->
<!-- textlint-disable -->
この記事は、[『みすてむず いず みすきーしすてむず その2 Advent Calendar 2026』](https://adventar.org/calendars/11627)の 17 日目の記事です。
<!-- textlint-enable -->

# 概要
2026 年現在の自宅サーバ構成と運用方針についての紹介記事。
1 時間くらいでざっと書いたので、細かいところはご容赦を。

# 構成
## ハードウェア
ThinkCentre M73 Tiny (2 台)
- CPU: Intel Core i3-4170T
- RAM: 16GB (増設)
- ストレージ: 128GB SSD / 512GB SSD
- ネットワーク: 有線 LAN

NEC 製ノート PC (1 台、故障した M73 Tiny の代打)
- CPU: Intel Core i7-2670QM
- RAM: 8GB
- ストレージ: 750GB HDD
- ネットワーク: 有線 LAN

Dell 製中古ゲーミング PC (1 台)
- CPU: Intel Core i7-7700
- RAM: 32GB
- ストレージ: 256GB NVMe SSD + 2TB HDD
- ネットワーク: 有線 LAN

旧メインマシン (ローカル LLM 専用機、1 台)
- CPU: Intel Core i7-8086K
- RAM: 64GB
- GPU: NVIDIA GeForce RTX 2070 (8GB)
- ストレージ: 2TB NVMe SSD
- ネットワーク: 有線 LAN

Synology DS918+ (1 台)
- ストレージ: 4 x 4TB HDD (Synology Hybrid RAID)

## ソフトウェア
- OS: Proxmox VE 8.4
- ローカル LLM 専用機: Ubuntu 24.04 + Strata

## サービス
- Active Directory Domain Service (Windows Server 2022)
- Dashy (ダッシュボード)
- Uptime Kuma + DSM Webhook → Teams 通知 (監視)
- Portainer (コンテナ管理)
- LibreChat (LLM チャットサービス)
- OpenWebUI (LLM チャットサービス)
- Karakeep (ブックマーク管理)
- Strata (ローカル LLM)
- Cloudflare Tunnel + Access (リバースプロキシ、Browser-based RDP)

# 経緯
新卒の頃は手元の PC の Hyper-V で満足できていたのが、Synology DS918+を購入したのがケチのつき始め。
やっぱり VM は NAS にバックアップしてナンボだよな、といろいろ仮想環境について調べ始め、Proxmox VE にたどり着く。
ThinkCentre M73 Tiny がタダみたいな値段で売っていたので 3 台購入し、Proxmox VE クラスタを構築。うち 1 台は故障したので、当座として NEC 製のノート PC に入れ替えた。
その後、やっぱりタダみたいな値段で売っていた Dell 製中古ゲーミング PC を購入し、Proxmox VE クラスタに追加。こいつには主に Docker コンテナを取りまとめた Ubuntu VM を載せている。
メインマシンをリプレースしたので、旧メインマシンはローカル LLM 専用機にした。Proxmox VE に入れるより、Strata で GPU と RAM を直接触らせたほうがいいと判断。
DS918+はストレージ専用機として、Proxmox VE クラスタやメインマシンのバックアップ先として活躍中。Cloudflared の予備コンテナも動かしている。

# 運用方針
できるだけ手をかけず安定稼働。これしかありますまい。
Docker コンテナは Portainer で管理し、VM は Proxmox VE の WebUI で管理。なるべくコマンドラインには触らない。本職じゃないので。
VM のバックアップは LXC で動かしている Proxmox Backup Server を使い、DS918+に保存。毎日フルバックアップだ。重複排除は Proxmox Backup Server にお任せ。
監視は Uptime Kuma と DSM の Webhook で行い、異常があれば Power Automate 経由で Teams へ通知が飛ぶ。
外部からのアクセスは Cloudflare Tunnel + Access のみに限定し、M365 認証を併用してセキュリティを確保。
SoftEther VPN は廃止し、リモートデスクトップは Cloudflare Access の Browser-based RDP に移行した。

# こだわりポイント
とにかくバックアップだ！
Proxmox VE の VM は Proxmox Backup Server で主要 VM を毎日バックアップ。
Synology DS918+の Active Backup for Business で、メインマシンを毎日バックアップ。
DS918+自体も Hyper Backup で外部ストレージに日 1 回バックアップ。

LibreChat には過去からのやり取り履歴が連綿と積み重なっているので、データベースバックアップには特に気を使っている。
Ubuntu VM 上で定期的にデータベースダンプを取得し、VM ごと Proxmox Backup Server でバックアップ。DS918+への写しは今のところ手動。
OpenWebUI にはバックアップ機能がなく、データベースをコンテナとして分離もできないので、コンテナの永続ボリュームを VM ごと Proxmox Backup Server でバックアップしている。

メインマシンや持ち出し PC は Active Directory に参加させ、グループポリシーで各種設定を一元管理。
いつどうなってもいいようにしている。

# 今後の展望
自宅サーバの運用は安定しているが、ハードウェアの老朽化が気になるところ。
Proxmox VE 8 はサポートが終わっているが、ハード面の問題で 9 への更新は停滞中。
Synology DS918+の後継は DS925neo+に決めたが、まだ買っていない。もう 9 年も動かしているので、いろいろガタが来てそう。

財布が夢くらい大きくなるといいのですけれど。

# まとめ
みんなも使おう Proxmox
みんなも取ろうバックアップ
元通り動くまでがバックアップですよ
