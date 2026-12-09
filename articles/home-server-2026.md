---
title: "自宅サーバ2026"
emoji: "🏠"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["自宅サーバ","Proxmox"]
published: false
---

<!-- TODO: 2026 年のアドベントカレンダーの名前とリンクを追記する -->
<!-- textlint-disable -->
この記事は、[『みすてむず いず みすきーしすてむず Advent Calendar 2026』](https://adventar.org/calendars/12786)の 17 日目の記事です。
<!-- textlint-enable -->

# 概要
2026 年現在の自宅サーバ構成と運用方針についての紹介記事。
去年との構成や運用の変化を、差分的につらつらと。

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

ローカル LLM 専用機 (旧メインマシン、1 台)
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

メインマシンをリプレースしたので、旧メインマシンはローカル LLM 専用機にした。
Strata で GPU と RAM を酷使するので、オーバーヘッドはないほうがいい。
他は[前年の記事](https://zenn.dev/haoblackj/articles/home-server-2025)を見てくれ。

# 運用方針
できるだけ手をかけず安定稼働。これしかありますまい。

本職じゃなく、誰からも金を取っていないサービスなので、LLM に投げっぱなし管理でいいかという気概の塊。
脆弱性対応を考えると、仕事でもないインフラの管理を真心こめた手作業では正直やっていられない。

一応 Proxmox の操作ができる API トークンは時限式にするくらいの配慮はある。
11 月くらいまでは Opus5.5 に委ねていたが、12 月現在はリソース最適化の因果も含ませつつ Gemini4 Neon に移管中。
Claudish がウザかった……。

監視は Uptime Kuma と DSM の Webhook で行い、異常があれば Power Automate 経由で Teams へ通知が飛ぶ。
外部からのアクセスは Cloudflare Tunnel + Access のみに限定し、GitHub 認証を併用してセキュリティを確保。
SoftEther VPN は廃止し、リモートデスクトップは Cloudflare Access の Browser-based RDP に移行した。

# こだわりポイント
LLM フレンドリーになるよう改築中。
Ceph もない Proxmox 程度なら素でもある程度見てくれるが、Docker をホスティングしている VM の管理になると、過去の運用経緯もあり、まだまだグチャグチャといったところ。
一度分析を走らせればある程度は運用も任せられるので、あとはどこまでスクリプトへの瓶詰めを突き詰められるかと、どこまでこちらの運用思想を妥協するかかなと。

# 今後の展望
自宅サーバの運用は安定しているが、ハードウェアの老朽化が気になるところ。
Proxmox VE 8 はサポートが終わっているが、ハード面の問題で 9 への更新は停滞中。
Synology DS918+の後継は DS925neo+に決めたが、まだ買っていない。もう 9 年も動かしているので、いろいろガタが来てそう。

あとメモリとっとと安くなってくれや。

# まとめ
元通りに動き出すまでがバックアップですよ。
