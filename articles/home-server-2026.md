---
title: "自宅サーバ2026"
emoji: "🏠"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["自宅サーバ","Proxmox","Cloudflare","localllm"]
published: false
---

<!-- textlint-disable -->
この記事は、[『みすてむず いず みすきーしすてむず Advent Calendar 2026』](https://adventar.org/calendars/12786)の 17 日目の記事です。
<!-- textlint-enable -->

# 概要
2026 年現在の自宅サーバ構成と運用方針についての紹介記事。
去年との構成や運用の変化を、差分的につらつらと。
今年の目玉は、運用を LLM に任せられる形への改築。

# 去年からの変更点
- ThinkCentre M73 Tiny が 1 台故障したので、当座として NEC 製ノート PC に入れ替えた
- 旧メインマシンをローカル LLM 専用機にした (Proxmox VE には入れず、Strata を直接動かす)
- 監視は Prometheus + Grafana をやめ、Uptime Kuma + DSM Webhook → Teams 通知へ移行した
- SoftEther VPN を廃止し、リモートデスクトップは Cloudflare Access の Browser-based RDP に移行した
- 外部アクセスの認証を M365 から GitHub に変えた
- 運用の手間を LLM へ投げるようになった

# 構成
## ハードウェア
| 機器 | 役割 | 台数 | CPU | RAM | ストレージ | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| ThinkCentre M73 Tiny | Proxmox VE ノード | 2 | Core i3-4170T | 16GB (増設) | 128GB SSD / 512GB SSD | |
| NEC 製ノート PC | Proxmox VE ノード | 1 | Core i7-2670QM | 8GB | 750GB HDD | 故障した M73 Tiny の代打 |
| Dell 製中古ゲーミング PC | Proxmox VE ノード (Docker 用 VM) | 1 | Core i7-7700 | 32GB | 256GB NVMe SSD + 2TB HDD | |
| ローカル LLM 専用機 | Strata | 1 | Core i7-8086K | 64GB | 2TB NVMe SSD | 旧メインマシン。GPU は RTX 2070 (8GB) |
| 現行メインマシン | DeepSeek Harness、ComfyUI | 1 | Ryzen 7 9800X3D | 64GB | 2TB NVMe SSD x 2 + 4TB HDD | GPU は RTX 5060 Ti (16GB) |
| Synology DS918+ | ストレージ | 1 | - | - | 4TB HDD x 4 (SHR) | |

ネットワークは全台有線 LAN。

## ソフトウェア
- Proxmox VE ノード: Proxmox VE 8.4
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
- DeepSeek Harness (LLM ハーネス、現行メインマシン)
- ComfyUI (画像生成、現行メインマシン)
- Cloudflare Tunnel + Access (リバースプロキシ、Browser-based RDP)
- Tailscale (Subnet Router、トラベルルーター経由の RDP)

# 経緯

メインマシンをリプレースしたので、旧メインマシンはローカル LLM 専用機にした。
Strata で GPU と RAM を酷使するので、オーバーヘッドはないほうがいい。
他は[前年の記事](https://zenn.dev/haoblackj/articles/home-server-2025)を見てくれ。

<!-- 草案（指摘3）: 経緯に入れ替えの理由を集める案。上の 3 行と差し替える想定。
ThinkCentre M73 Tiny が 1 台故障したので、当座として NEC 製のノート PC に入れ替えた。
メインマシンをリプレースしたので、旧メインマシンはローカル LLM 専用機にした。
Proxmox VE に入れるより、Strata で GPU と RAM を直接触らせたほうがいいと判断。酷使するので、オーバーヘッドはないほうがいい。
SoftEther VPN は遅延が激しく RDP の常用に耐えず、更新も GUI 経由で手間だったので廃止した。
他は前年の記事を見てくれ。
-->

# 運用方針
できるだけ手をかけず安定稼働。これしかありますまい。

本職じゃなく、SLA もなく、誰からも金を取っていないサービスなので、LLM に投げっぱなし管理でいいかという気概を持つに至った。
脆弱性対応を考えると、仕事でもないインフラの管理を真心こめた手作業では正直やっていられない。

一応 Proxmox の操作ができる API トークンは時限式にするくらいの配慮はある。
そのうち LLM に使わせる認証も、Teleport なりに移行しようかなと検討中。

11 月くらいまでは Opus5.5 に委ねていたが、12 月現在はリソース最適化の因果も含ませつつ Gemini4 Neon に移管中。
Claudish がウザかった……。

<!-- 草案（指摘8）: 説明なしの固有名詞への補足案。【】は Hiro が埋める所。
- Gemini4 Neon: 初出で「Gemini4 Neon（【一言説明】）」とする。後に出てくる「Neon」が同じものだと分かるように。
- Claudish: 「Claudish（【何か】）がウザかった……。」のように何者かを一言。正体が分かれば冗談が伝わる。
- Teleport: 「Teleport（サーバへのアクセスを証明書ベースでまとめて管理するツール）なりに」
- Strata: 初出で「Strata（MoE のエキスパートを RAM に置いて、大きなモデルを少ない VRAM で動かすローカル LLM エンジン）」。リンクを貼るなら GitHub のリポジトリ。
- DeepSeek Harness: 「DeepSeek Harness（【何か。例: CLI のコーディングエージェント】）」
-->

<!-- 草案（指摘5）: 下の 3 行（Strata、DeepSeek Harness、ComfyUI）を独立した節にする案。
運用方針の節から抜き、「こだわりポイント」の前あたりに置く。本文はそのまま。
# ローカル LLM の使い道
ローカル LLM 専用機には Strata を突っ込んで、（以下 3 行そのまま）
-->
ローカル LLM 専用機には Strata を突っ込んで、現行メインマシンにインストールした DeepSeek Harness から叩いている。
これも Neon に最適化をぶん投げたら、ネット環境が悪いところから繋ぐ Claude Code くらいの速度にはなった。
ComfyUI を自由に触れるようにしているので、生成プロンプトより LLM へのディレクションを深く考えるようになった。

監視は Uptime Kuma と DSM の Webhook で行い、異常があれば Power Automate 経由で Teams へ通知が飛ぶ。
<!-- 草案（指摘4・認証）: 認証の説明が「こだわりポイント」と重なるので、こちらは入口だけ言う案。
外部からのアクセスは Cloudflare Tunnel + Access のみに限定している。認証まわりは後述。
-->
外部からのアクセスは Cloudflare Tunnel + Access のみに限定し、GitHub 認証を併用してセキュリティを確保。
SoftEther VPN は廃止し、リモートデスクトップは Cloudflare Access の Browser-based RDP に移行した。
トラベルルーターからオンラインに出ていける環境に限っては、Tailscale の Subnet Router 経由で直接 RDP することもある。

# こだわりポイント
<!-- 草案（指摘4・LLM 運用）: LLM への委任の話が運用方針と分かれているので、片方へ寄せる案。
案A: この 3 行を運用方針の「LLM に投げっぱなし管理」の段落の直後へ移し、こだわりポイントは認証の話だけにする。
案B: 逆に運用方針の LLM の段落（SLA、API トークン、Teleport、Opus から Neon への移管）をこちらへ移し、運用方針は監視と外部アクセスだけにする。
主題が LLM なので、こだわりポイントに LLM を集める案B のほうが「今年の目玉」として目立つ。
-->
LLM フレンドリーになるよう改築中。
Ceph もない Proxmox 程度なら素でもある程度見てくれるが、Docker をホスティングしている VM の管理になると、過去の運用経緯もあり、まだまだグチャグチャといったところ。
一度分析を走らせればある程度は運用も任せられるので、あとはどこまでスクリプトへの瓶詰めを突き詰められるかと、どこまでこちらの運用思想を妥協するか、かなと。

外部アクセスにかかる認証は Cloudflare Access にすべて寄せている。
GitHub のパスキー認証にタダ乗りしてセキュリティを享受する形だ。
Browser-based RDP はさらに Windows 側の ID/PW 認証も求められるので、なんとなくセキュリティがよりしっかりしているという気分を味わうことができる。

<!-- 草案（指摘9）: 弱点の話としてバックアップを入れる場合の案。入れないならこのコメントごと消す。
# 弱点: バックアップが止まっていた
前年に「とにかくバックアップだ！」と書いておいて、こっそり止まっていたものがある。
AD のリストアや再構築のゴタゴタで、Proxmox Backup Server（LXC）への再登録が一部の VM で漏れていた。
LibreChat の DB ダンプも、いつの間にか cron から呼ぶスクリプトが消えて止まっていた。失敗を知らせる仕組みがないので、気づけなかった。
どちらも直して、ダンプは別のコンテナへ全件復元して件数が合うところまで確かめた。NAS への写しと失敗の通知はまだない。
元通り動くまでがバックアップですよ。
-->

# 今後の展望
自宅サーバの運用は安定しているが、ハードウェアの老朽化が気になるところ。
Proxmox VE 8 はサポートが終わっているが、ハード面の問題で 9 への更新は停滞中。
Synology DS918+の後継は DS925neo+に決めたが、まだ買っていない。もう 9 年も動かしているので、いろいろガタが来てそう。この前も電源アダプタがオシャカになったしな。

あと RAM とっとと安くなってくれや。

# まとめ
ロマンは楽しんでこそ。
