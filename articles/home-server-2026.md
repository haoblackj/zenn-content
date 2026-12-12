---
title: "自宅サーバ2026"
emoji: "🏠"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["自宅サーバ","Proxmox","Cloudflare","localllm"]
published: true
published_at: 2026-12-17 00:00
---

<!-- textlint-disable -->
この記事は、[『みすてむず いず みすきーしすてむず Advent Calendar 2026』](https://adventar.org/calendars/12786)の 17 日目の記事です。

訳あって譲っていただいた枠ゆえ、いつもよりも多めに書いております。
<!-- textlint-enable -->

# 概要
2026 年現在の自宅サーバ構成と運用方針についての紹介記事。
今年のモットーは、いかに LLM 任せにするか。
[去年の記事](https://zenn.dev/haoblackj/articles/home-server-2025)はこちら。

# 去年からの変更点
- ThinkCentre M73 Tiny が 1 台故障したので、当座として NEC 製ノート PC に入れ替えた
- 旧メインマシンをローカル LLM 専用機にした (Proxmox VE には入れず、Strata を直接動かす)
- 監視は Prometheus + Grafana をやめ、Uptime Kuma + DSM Webhook → Teams 通知へ移行した
- SoftEther VPN を廃止し、リモートデスクトップは Cloudflare Access の Browser-based RDP に移行した
- 外部アクセスの認証を M365 から GitHub に変えた
- 運用の手間を LLM へ投げるようになった

# 構成

![自宅サーバ 2026 の全体構成](/images/home-server-2026-architecture.png)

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
- Active Directory Domain Services (Windows Server 2022)
	- VM 2 台に分散
- Dashy (ダッシュボード)
- Uptime Kuma + DSM Webhook → Teams 通知 (監視)
	- Power Automate 経由
- Proxmox Backup Server (バックアップ)
- Portainer (コンテナ管理)
- LibreChat (LLM チャットサービス)
- OpenWebUI (LLM チャットサービス)
- Karakeep (ブックマーク管理)
- Strata (ローカル LLM)
- DeepSeek Harness (LLM ハーネス、現行メインマシン)
- ComfyUI (画像生成、現行メインマシン)
- Cloudflare Tunnel + Access (リバースプロキシ、Browser-based RDP)
- Tailscale (自宅 Subnet Router + 出先トラベルルーター。超低遅延 RDP 用)

# 運用方針

監視は Uptime Kuma と DSM の Webhook で行い、異常があれば Power Automate 経由で Teams へ通知が飛ぶ。

外部からのアクセスは、基本的に Cloudflare Tunnel + Access に限定している。
長期外出の際は、Tailscale を仕込んだトラベルルーターで出入りしたりもする。
認証まわりは後述。

## LLM に運用を任せる
本職じゃなく、SLA もなく、誰からも金を取っていないサービスなので、LLM に投げっぱなし管理でいいやという気概を持つに至った。
脆弱性対応を考えると、仕事でもないインフラの管理を真心こめた手作業は正直やっていられない。

なので、現在 LLM フレンドリーになるよう改築中。
Ceph もない Proxmox 程度なら素でもある程度見てくれるが、Docker をホスティングしている VM の管理になると、過去の運用経緯や私の知識不足もあり、まだまだといったところ。

クラスタ内各ノードのステータス・各 VM の状態・バックアップのデータ検証が異常を示していないか……という定常的な確認くらいなら、LLM にいちいち確認させるまでもない。

ログ引っこ抜いて整形して NAS に吐き出すスクリプト書いて cron に登録しといて、で十分だ。
なんなら ERROR 以上が出てたらダッシュボードにフラグ立てといて、までやってもいい。

VM や LXC のデプロイも手動でやる必要はなく、声をかけたら適切なスクリプトを LLM が選んで、ISO やイメージの取得から起動後の設定までやってくれる……のが理想だ。
Linux はある程度形になったのだが、Windows をデプロイするにあたっては、まだまだ考えないといけないことが多い。

ちなみに、これを界隈では瓶詰めと呼ぶそうな。

https://arxiv.org/abs/2610.08775

一方、障害予兆検知となると、個人レベルでは LLM へ定期的にログを放り込んだほうが早い。
スクリプトの保守管理や Proxmox 等更新にかかる影響範囲調査なども、LLM に委ねるのが楽だ。^[確実とまでは言えないが。]

なお肝心の依頼先 LLM は、11 月くらいまでは Opus5.5 に委ねていたが、12 月現在は Gemini4 Neon に移管中。

### なぜ移管するのか

人間は怠け者なので^[主語と器はデカければデカいほどいい]、普通に仕事をさせているだけでは、特定のサービスへすぐ依存してしまう。

デキる管理者は、ある日いきなり『これ当社のポリシーでダメなんでやりません』と LLM に言われても、すぐに別のサービスへ移行できるものだ。^[実験条件をコンタミさせるなどのサボタージュ行為をされても、別のサービスで実験切り直しができれば被害は最小限にできる……という期待が持てる]

あと Claudish (Claude-English) がウザい……『効く』だの『台本(script の和語)』だの『木(worktree の和語)』だの……思い出すだけで虫酸が走る。

yomiyasu（AI 生成の日本語を『読みやす』くするスキル）も試したが、結局 Claude の不始末を Claude に直させるのは無理筋らしい。

:::message
yomiyasu 自体は大変良いものです。みんなも使おう。
:::

https://github.com/nanaism/yomiyasu

と、なんとなく思っていたとき、Gemini4 Neon を使って【※任意のシステム名】を最適化しましょう、というトレンドがどこからともなく流れてきた。^[君も任意のシステム名を入れてNeonに投げてみよう。]
とりあえず Neon へ自宅インフラへのアクセス権を与えて好きにさせてみたところ、考慮漏れの嵐、構成表と実態の差異が面白いほど出てきた。

仕様上 1Gbps 接続だと思ってたら 2.5Gbps までいける NIC だったとか。
DHCP サーバが実は完全独立でふたつ存在して、たまたま設定値が同じだから問題なかっただけだったとか。

こりゃ素敵だ、となり、Neon へ移管することにしたのだった。

:::message
冷静になってみれば、単に担当者変えたから盲点が外れただけでは、という気分もないではない。
:::

## 認証と外部アクセス

プライベートなサービスではあるが、一応 Proxmox の操作ができる API トークンは時限式にするくらいの配慮はある。
スクリプトにするまでもない単一操作は API、幾つかの操作が絡むならスクリプトで、というイメージ。
LLM に使わせる SSH の認証も、そのうち Teleport なりに移行しようかなと検討中。

https://goteleport.com/docs/get-started/deploy-community/

AD は引き続き、NAS アクセスへの認証基盤と、GPO による各クライアントへの設定配布のために運用している。
DNS と、せっかくだから DHCP サーバも同居させている。^[自宅サーバ勢の自宅には、Volume License の数合わせで買った CAL がダダ余りしているのである]
上記で重複してしまっていた 2 台は、ちゃんと DHCP フェイルオーバーで連結した。
これで片方が落ちても安心ってワケ。
<!-- textlint-disable -->

[AD と DHCP は一緒じゃないほうがいいという噂](https://jpwinsup.github.io/blog/2023/10/23/ActiveDirectory/Authentication/design-consideration/#:~:text=%E3%81%96%E3%81%84%E3%81%BE%E3%81%99%E3%80%82-,DHCP%20%E3%81%A8%E3%81%AE%E5%90%8C%E5%B1%85%E3%82%82%E9%9D%9E%E6%8E%A8%E5%A5%A8%EF%BC%81,-AD%20%E3%81%AE%E6%A9%9F%E8%83%BD)も耳にするが、管理の都合だ。^[AD ハードニング的には、DHCP の DNS 動的更新に専用アカウントを割り当てておけばいいらしい。]
ぶっちゃけ落ちて困るのは身内だけだ。
知ったこっちゃない。
<!-- textlint-enable -->

一方、SoftEther VPN は脆弱性管理の側面から廃止した。
Windows サーバに入れていたのだが、更新があまりに面倒くさすぎたのだ。
RDP を使おうとすると遅延が無視できないレベルだったのも要因のひとつ。

外部アクセスにかかる認証は Cloudflare Access に委ねている。
GitHub のパスキー認証にタダ乗りしてセキュリティを享受する形だ。
Browser-based RDP はさらに Windows 側の ID/PW 認証も求められるので、なんとなくセキュリティがよりしっかりしているという気分を味わうことができる。

https://blog.cloudflare.com/ja-jp/browser-based-rdp

<!-- textlint-disable -->
Cloudflare が単一障害点ですよねと言われたら「そうですね」だ。^[そんな日には『インターネット壊れちゃった』なので、俺もお前も仕事に奔走している。恐れるな。]
<!-- textlint-enable -->
<!-- textlint-disable -->

一応、Subnet Router を有効にした Tailscale を Proxmox 上の LXC として動かしているので、Cloudflare が落ちていても自宅に乗り込めはする。
Tailscale が Cloudflare インフラから完全独立してるかどうかは知らない、知ってても言わない。
<!-- textlint-enable -->
出先 PC に Tailscale が入れられなくたって構わない。
皆さんの鞄にもひとつは入っている GL.iNet のトラベルルーターに接続すれば、気分はさながら拠点間 VPN だ。
RDP も超低遅延でやりたい放題。素敵。

# ローカル LLM

ローカル LLM 専用機には Strata (LLM を動かすエンジン) を突っ込んで、現行メインマシンにインストールした DeepSeek Harness (UI のようなもの) から叩いている。

https://github.com/Niko1221/Strata

https://www.deepseek.com/en/harness/

これも Neon に最適化をぶん投げたら、ひと昔前の Claude Code くらいの速度にはなった^[感覚比]。
最近は Qwen4-35B-A3B をいろいろ試している。ローカル LLM にしては賢い。
フロンティアモデルと比べてはいけない。

ComfyUI に直接プロンプトを投げることは減り、代わりにディレクションする時間が増えた。
やったね……と思いきや、Neon に組ませたハーネスが思ったよりフロンティアモデルの性能前提だったりして、未だにちまちま Neon に面倒を見させたりしている。

:::message
最近出た GPT 6.3 Astra に敵対的レビューをさせたら、Neon の作り込んだ仕組みが原因で最終成果物の質が落ちていたことも発覚した。
どんなモデルも万能ではないので、たまには視点を変えることも大切。
:::

やってみたければ、やかもちさんの下記記事のとおりに入れていけばいい。
コメント欄にも有用な情報がある。必見。

https://chimolog.co/strata-guide/

# 反省点: バックアップが止まっていた
前年に「とにかくバックアップだ！」と書いておきながら、その時点ですでに止まっていたものがあった。

結論から言うと、AD のリストアや再構築のゴタゴタで、一部 VM の Proxmox Backup Server への再登録が漏れていたという顛末。
<!-- textlint-disable -->

LibreChat の DB ダンプも、いつの間にか cron から呼ぶスクリプトが消えて止まっていた。^[『登録・チェック・スクリプトが消えるなんてあり得ない』
そんなことないだろ！
どう考えたって勝手に消えるだろ！
明日には作ったこと忘れてるだろ！
バックアップ先とされていたディレクトリに行ってももぬけの殻だろ！
もうお前は！ 会えないだろ！！！]
<!-- textlint-enable -->

どちらも LLM に直させて、ダンプは別のコンテナへ全件復元して件数が合うところまで確かめた。
NAS の外付け USB へのセカンダリバックアップ^[これを Opus5.5 は『写し』と言いやがる]も回している。そのうえデータは内蔵別ドライブへも逃がしているので、壊れても最悪はなんとかなりそう。
バックアップ失敗の通知^[Claude 的に言えば『知らせ』となるらしい]は、いま作らせている自宅用ダッシュボードに掲示予定。

元通り動くまでがリストアですよ。

<!-- textlint-disable -->

:::message
書いている間に、Uptime Kuma から Teams に吐き出す形でもいいか、と思いついた。異常があったときだけ出すようにしているので、日常的にはあまりノイズにならないし。

自宅回線が落ちたら通知出ませんよね、はいそうです。
:::

<!-- textlint-enable -->

# 今後の展望
自宅サーバの運用は安定してきているが、ハードウェアの老朽化は依然気になるところ。

Proxmox VE 8 はサポートが終わっているが、ハード面の問題で 9 への更新は停滞中。
2011 年に買ったノート PC なんか、再起動した日には二度と起きてこなさそうだろ。
保守部品在庫なんかもぬけの殻だろ。

Synology DS918+の後継は DS925neo+に決めたが、まだ買っていない。もう 9 年も動かしているので、いろいろガタが来てそう。この前も電源アダプタがオシャカになったしな。

あと RAM とっとと安くなってくれや。

# まとめ
<!-- textlint-disable -->

怠惰を求めて勤勉に行き着くか……
<!-- textlint-enable -->