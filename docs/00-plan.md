# 00. 学習計画（M0）

**モード**: M0 学習計画 / 生成日: 2026-12-13 / **状態: 承認済み（第3版・2026-12-19）**
**今回の範囲**: 第1部 Linux と、その前に置く「AWS の地図」（A1〜A6）の並び
**素材**: `docs/_roadmap-linux-source.md`（roadmap.sh/linux 全102トピック。2026-12-13 取得）
**生成ルール**: `docs/_prompt.md`（v1・2026-12-13。roadmap-sh-django の `docs/_prompt.md` v3 の §0.5・§0.6 をそのまま引き継ぎ、Linux 向けの読み替えを §0.7 に置く）

本編は1回ずつ作り、1回ごとに確認を受けます。

> **第2版の変更（2026-12-13）**: 読み手の決定を反映した。(1) 期間は決めない。ミドル・シニアエンジニアとして必要なことをしっかり学ぶ。そのため Linux を「軽め」から「実務で困らない深さ」に変え、6回から5章・20回に広げた。(2) 静的なページだけでなく、**アプリを1つ動かして**、サーバーの上でアプリがどう動くのかをイメージできるようにする。アプリは Django ＋ Django Ninja で作る。

> **第3版の変更（2026-12-19）**: 読み手の希望（「AWS のいろんなサービスについて知っておきたい。まずは構成図を読み書きできるようになりたい」「主要なサービスは触りたい」）を反映し、順番を **AWS の地図（A1〜A6）→ Linux 第1章 → AWS 実践** に組み直した。構成図を読むのに Linux の深い知識はまだ要らないため。Linux の第2〜5章・ネットワーク・Terraform・DevOps は、AWS で必要になったときに挟む（§0.1）。

---

## 0. このリポジトリで何をするか

インフラはすべてこのリポジトリで学びます。木・金・日に1回ずつ進めます。期間は決めません。

| 部 | 内容 | roadmap.sh |
| --- | --- | --- |
| **第1部** | **Linux** ← 今回の計画 | [linux](https://roadmap.sh/linux) |
| 第2部 | ネットワーク基礎 | [linux](https://roadmap.sh/linux) と [devops](https://roadmap.sh/devops) の Networking |
| 第3部 | AWS（System Design と並走） | [aws](https://roadmap.sh/aws) / [system-design](https://roadmap.sh/system-design) |
| 第4部 | Terraform | [terraform](https://roadmap.sh/terraform) |
| 第5部 | DevOps（CI/CD が中心） | [devops](https://roadmap.sh/devops) |
| 第6部 | DevSecOps・監視 | [devsecops](https://roadmap.sh/devsecops) |

- **全体のゴール**: インフラを作る側として、ミドル・シニアエンジニアに必要な基礎力をつけます。最低ラインは「**構成図を見て、箱と線の意味を説明できる**」ことです
- **やらないこと**: Kubernetes（会社で使っておらず、AWS の ECS で足りるため）。会社の構成は題材にしません
- 第2部以降の計画は、その部に入るときに M0 を作ります

### 0.1 進む順番（第3版・2026-12-19 決定）

上の表の「部」は中身の分け方です。**進む順番は、次のとおりにします。**

| 順 | やること | 中身 | 回数の目安 |
| --- | --- | --- | --- |
| 1 | **AWS の地図**（第3部の入口） | 構成図の読み方と、主なサービスの「何のため・なぜ要るか・いつ使うか・いつ使わないか」。毎回、最後に1つだけ AWS で作って、動かして、消す | A1〜A6（§0.2） |
| 2 | **Linux 第1章** | サーバーに入って、Web を公開するまで | L1〜L6 ＋ PJ1（§4） |
| 3 | **AWS 実践**（第3部の本体） | ひとこと掲示板を AWS に載せ、構成図を育てる: EC2 → ALB で2台 → RDS をプライベートサブネットへ → ECS（Fargate）＋ ECR。必要なら CloudFront・S3・SQS | 入るときに M0 を作る |
| 4 | 必要になったら挟む | Linux 第2〜5章（§4）・第2部 ネットワーク・第4部 Terraform・第5部 DevOps・第6部 DevSecOps・監視 | — |

- 順番を変えるのは、**章や部の切れ目だけ**です。切れ目ごとに「次に何をするか」を読み手が決めます
- 「必要になったら挟む」の目安: AWS 実践で、サーバーの中の作業（専用ユーザー・systemd・ログ）が要る所で Linux 第2章、DB で第3章、守りで第4章を挟みます。VPC・サブネット・DNS で詰まったら第2部を挟みます

### 0.2 AWS の地図（A1〜A6）

**ゴール**: AWS 公式の構成図を1枚見て、箱と線の意味を口で説明できる。自分の掲示板の構成図を draw.io で描ける。

| 回 | テーマ（画面の言葉） | 覚えるサービス | ④ 作って確かめる | 🛠️ アウトプット（`projects/aws-map/` に残す） |
| --- | --- | --- | --- | --- |
| A1 | 構成図の大きな枠を読む | Region・AZ（データセンターのまとまり）・VPC（自分専用のネットワーク）・サブネット | VPC とサブネットを作り、リソースマップ（AWS が描く図）を見る | **自分の VPC の構成図**を draw.io で描き、公式の図・リソースマップと見比べる |
| A2 | アプリを動かす箱は3種類。いつどれを使う？ | EC2・ECS（Fargate）・Lambda | EC2 を1台起動する。Lambda で「hello」を返す関数を作る | roadmap.sh [EC2 Instance](https://roadmap.sh/projects/ec2-instance): A1 の VPC に EC2 を立て、自分のページをブラウザで出す（サーバーの中の設定は AI が用意する。中身は Linux 第1章で学ぶ） |
| A3 | お客さんが入ってくる道 | Route 53・CloudFront・ALB・セキュリティグループ | EC2 の入口（ポート）を開け閉めして、つながる・つながらないを見る | roadmap.sh [Bastion Host](https://roadmap.sh/projects/bastion-host): 外から入れる踏み台 → プライベートサブネットのサーバー、の2台構成を作り、構成図に描く |
| A4 | データの置き場所 | RDS・DynamoDB・S3・ElastiCache | S3 にファイルを置く | **S3 で自分のページを公開**する（A2 の EC2 との違いを表にする） |
| A5 | 裏方（権限・見張り・仕事の受け渡し） | IAM・CloudWatch・SQS | 権限の少ないユーザーを作る。EC2 の CPU のグラフを見る | **CPU が上がったらメールが届く**アラームを作り、わざと CPU を上げて届くのを確かめる |
| A6 | まとめ: 本物の構成図を説明し、自分の構成図を描く | （A1〜A5 の全部） | AWS 公式の構成図を1枚、口で説明する | **ひとこと掲示板を AWS に載せる構成図**と、「なぜその箱を選んだか」の短い設計メモ（AWS 実践の設計図になる） |

- 毎回、AWS 公式の [Architecture Center](https://aws.amazon.com/architecture/) から本物の構成図を1枚選び、「この箱は何で、なぜここにあるか」を読む練習をします
- 各サービスは「**何のため・なぜ要るか・いつ使うか・いつ使わないか・似たサービスとの違い**」の5つで 📇 サービスカードにし、`docs/03-aws/service-cards.md` に貯めます
- A2 は、前に「わからない」と答えた「EC2・ECS・Lambda のどれを使う？」の答え合わせの回です
- 教材の置き場所: `docs/03-aws/map/a<NN>-<名前>.md`。細かい作り方は、A1 を作る前に `docs/_prompt.md` に「AWS の地図」用の読み替えを足します

### 0.3 AWS の料金の決まり

- AWS のアカウントは本人のものを使います。予算の通知（Zero spend budget）は設定済みです（Notion のルーティンリストのメモより）
- **各回の始めに**、その回で使うサービスの料金を AWS 公式の料金ページで確かめて書きます（推測で書きません）
- **各回の終わりに**、作ったものをすべて消す手順と、「消えたかの確かめ方」を必ず置きます
- ALB・RDS・NAT Gateway など、動かしている時間だけ料金がかかるものは、作ったらその回のうちに消します
- 独自ドメインのように毎年お金がかかるものは使いません（使うなら、その前に読み手に聞きます）

---

## 1. 第1部の到達点

**ひとことで言うと**: 「**1台の Linux サーバーに、Web アプリを安全に載せて、動かし続け、壊れたら自分で原因を見つけて直せる**」ようになります。

第3部の AWS で EC2（クラウドのサーバー）を使うと、この作業をそのままクラウドでやることになります。第1部は、その土台を Mac の中の仮想サーバーで固めます。

| # | 到達点 | 満たす章 | 確かめ方 |
| --- | --- | --- | --- |
| 1 | サーバーに入り、ソフトを入れて、ブラウザから見られる | 第1章 | Mac のブラウザで `http://<サーバーの IP>` を開くと、自分のページが出る |
| 2 | アプリを root ではない専用ユーザーで、サービスとして動かし続けられる | 第2章 | アプリを `kill -9` で落としても数秒で戻る。`sudo reboot` の後も画面が出る |
| 3 | データを守れる（DB を分ける・定期的にバックアップする・ディスクを溢れさせない） | 第3章 | DB を消してしまっても、バックアップから投稿を戻せる |
| 4 | サーバーを外からの攻撃に対して固められる | 第4章 | パスワードでの SSH ログインが断られる。開けていないポートにはつながらない |
| 5 | 「重い」「落ちた」に対して、数字とログを根拠に原因を言える | 第5章 | わざと起こした障害の原因を、コマンドの出力を根拠に1行で言える |
| 6 | 繰り返す作業をスクリプトにできる | 第5章 | `./deploy.sh` 1回で、手元の変更がサーバーに届く |

---

## 2. 練習するサーバー（環境）

### 2.1 Multipass で、Mac の中にサーバーを作る（決定済み）

**Multipass**（マルチパス）は、Ubuntu の仮想マシン（Virtual Machine）をコマンド1つで作れるツールです。仮想マシンとは、Mac の中に作る「もう1台のパソコン」のことです。仮想マシンは自分の IP アドレスを持つので、「IP を調べる → SSH で入る → ブラウザで IP を開く」という流れが、AWS の EC2 とほぼ同じになります。入らなかったときは Lima に切り替えます。

### 2.2 環境準備

✅ **検証済み（2026-12-13 / Multipass 1.17.2+mac / macOS 26・Apple Silicon）**: 下の表を上から順に打って確かめました。

| # | コマンド（Mac のターミナルで打つ） | 役割 | 結果 |
| --- | --- | --- | --- |
| 1 | `brew install --cask multipass` | Multipass を入れる（パスワードを聞かれる） | 入った（1.17.2）。`!` 付きの Claude Code からはパスワードを打てないので、ターミナル.app で打つ |
| 2 | `multipass version` | 入ったか確かめる | `multipass 1.17.2+mac` |
| 3 | `multipass find` | 作れる Ubuntu の版を一覧で見る。LTS（長期サポート版）を使う | 最新の LTS は 26.04 |
| 4 | `multipass launch 26.04 --name check` | 試しに1台作る | 初回はイメージのダウンロードで数分かかる |
| 5 | `multipass list` | 動いているか、IP アドレスが付いたかを見る | `Running` / `192.168.252.2` / `Ubuntu 26.04 LTS` |
| 6 | `multipass exec check -- systemctl is-system-running` | 中で systemd が動いているかを見る | `running` |
| 7 | `multipass delete --purge check` | 試しの1台を消す | `No instances found.` |

- 使う Ubuntu の版は **Ubuntu 26.04 LTS**（カーネル 7.0、aarch64）です
- ⚠️ つまずき: Multipass を「ターミナル以外のアプリ」（例: cmux）から使うと、`No route to host` で入れないことがあります。原因は macOS の **ローカルネットワーク** の許可です。**システム設定 → プライバシーとセキュリティ → ローカルネットワーク** で、そのアプリをオンにします（根拠: https://developer.apple.com/forums/thread/811712 ）
- 💡補足: 会社や AWS では、**Amazon Linux** という別の Linux もよく使われます。ソフトの入れ方（`apt` か `dnf` か）などが違うだけで、考え方は同じです。この違いは L2 で表にします

---

## 3. 題材：「ひとこと掲示板」を1台のサーバーで育てる

### 3.1 アプリ

名前とひとことを投稿すると、一覧に並ぶだけの小さな掲示板です。**アプリのコードは学習の対象ではありません。** AI が用意し、読み手は「サーバーの上でアプリがどう動いているか」を学びます。

| 部品 | 使うもの | 選んだ理由 |
| --- | --- | --- |
| 画面 | HTML ＋ JavaScript 1ファイル | ビルドが要らず、nginx がそのまま配れる |
| API | Django ＋ Django Ninja ＋ gunicorn | 読み手がいちばん慣れている組み合わせ（roadmap-sh-django）。gunicorn は Django を本番で動かすときの定番のアプリサーバー |
| DB | 最初は SQLite（ファイル1つ）→ 第3章で MySQL | 「DB をファイルからサーバーに分けると何が変わるか」を体験するため |

- このアプリは第1部だけで終わらせません。**第3部（AWS）・第4部（Terraform）・第5部（DevOps）でも、同じアプリを載せ替えて**比べます。EC2 → RDS（AWS の DB）→ ロードバランサー、と構成図が育っていきます
- URL 短縮アプリ（roadmap-sh-django で作っているもの）は、月・火・水・土のバックエンドの題材のまま残します。インフラの題材と分けて、2つの学習の進み具合が絡まないようにします

### 3.2 第1部が終わったときの構成

```mermaid
flowchart LR
    subgraph Mac["Mac（あなたのパソコン）"]
        B["ブラウザ"]
        T["ターミナル"]
    end
    subgraph VM["web1（Multipass の仮想マシン / Ubuntu）"]
        FW["ファイアウォール<br/>22・80 だけ開ける<br/>（L16）"]
        N["nginx<br/>入口・画面を配る<br/>（L2・L8）"]
        A["アプリ（gunicorn ＋ Django）<br/>専用ユーザーで動く<br/>（L7〜L11）"]
        DB["MySQL<br/>（L12）"]
        D["systemd<br/>起動・見張り<br/>（L5・L10）"]
        BK["バックアップ<br/>毎晩自動<br/>（L13）"]
        L["/var/log<br/>ログ<br/>（L6・L14・L19）"]
    end
    T -- "① SSH :22（L1・L15）" --> FW
    B -- "② HTTP :80（L2）" --> FW
    FW --> N
    N -- "③ /api だけ渡す（L8）" --> A
    A -- "④ SQL（L12）" --> DB
    D -. "見張る" .-> N
    D -. "見張る" .-> A
    BK -. "毎晩コピー" .-> DB
    N -. "書く" .-> L
    A -. "書く" .-> L
```

図の見方: 実線の①〜④は、リクエストが通る道です。点線は、裏で動いている係です。（L◯）は、その部品を学ぶ回を表します。この図は、第3部で AWS の構成図に描き直します（例: web1 → EC2、MySQL → RDS、ファイアウォール → セキュリティグループ）。

### 3.3 「完成見本」の出し方

roadmap-sh-django の §0.6 と同じ「見本 → 穴 → 教材」の流れにします。ただし、Linux の回は「コード」ではなく「サーバーに打つコマンドと設定」が中心なので、見本の形を変えます。

| 段 | Django 教材 | この教材（Linux） |
| --- | --- | --- |
| ② 完成見本を触る | `見本: 第N回` のコミットを動かす | AI が作った設定（`samples/lNN.yaml`）で、**見本用のサーバー `sample` を作って**ブラウザで触る |
| ③ 裏のやり取りを見る | DevTools の Network タブ | DevTools の Network タブ ＋ サーバーのログ（`tail -f`）や `ps`・`ss` を並べて見る |
| ④ 分解して作り直す | 穴の空いたコードを書く | 自分の `web1` に、**自分の手でコマンドを打ち、設定を書いて**同じ状態を作る |
| ⑤ 画面で確かめる | 画面で同じ動きになるか | `sample` と `web1` を、ブラウザの2つのタブで並べて比べる |

- 💡補足: 見本の設定は **cloud-init**（クラウドイニット）という仕組みで書きます。サーバーを作るときに「最初にこれをやっておいて」と渡すメモのことです。AWS の EC2 でも同じ仕組み（ユーザーデータ）を使うので、第3部で再会します
- 見本のサーバーは、確かめ終わったら毎回消します（`multipass delete --purge sample`）
- **コミットは Django と同じ並びにします**（2026-12-13 決定）: 1回につき `見本: L<N> …`（`samples/lNN.yaml`）→ `教材: L<N> …`（教材の本文）の2つです。穴は「前の回を終えた web1」なので、`穴:` のコミットは作りません。詳しくは `docs/_prompt.md` §0.7.0

---

## 4. 回の一覧

**5章・20回 ＋ 各章末の PJ（roadmap.sh のプロジェクト）＋ M2**。

- **1回で新しく学ぶことは1つ**です（表の「新しく学ぶこと」）。ほかのコマンドは、その回の道具として 📇 用語カードで短く扱います
- **5つの問い**（とは何か・なぜ必要か・どんな仕組みか・何が良いか・何が悪いか）は、仕組みごと新しいものが初めて出る回（表の ✅）で使います
- **基礎の回と応用の回**: Linux の各回は小さいので、1回の中で「小さな実験（基礎）→ web1 に組み込む（応用）」まで進めます。1回に収まらなかったときは、その回だけ基礎と応用に割ります
- **章の終わりは区切り**です。章末で「次の章に進むか、いったん別の部（ネットワークや AWS）を挟むか」を決めます。同じ題材を何週間も続けて疲れないようにするためです
- 🧪 は「壊してみる」です。実務でよく出会う壊れ方を、わざと起こして読みます

### 第1章 サーバーに入って、Web を公開する

| # | タイトル（画面の言葉） | 新しく学ぶこと | 5問 | 🧪 壊してみる | 道具 |
| --- | --- | --- | --- | --- | --- |
| L1 | 自分のサーバーを1台つくって、中に入る | **SSH**（鍵で入る） | ✅ | 鍵なしで入って `Permission denied (publickey)` | `multipass` `ssh` `pwd` `ls` `cd` `man` |
| L2 | ブラウザに「Welcome to nginx!」を出す | **パッケージ管理**（apt） | ✅ | `sudo` なしで入れようとする | `sudo` `apt` `which` |
| L3 | 自分のページに差し替える | **ディレクトリ構造**（どこに何があるか） | — | 違う場所に置いて、表示が変わらない | `nano` `cp` `mv` `mkdir` `>` |
| L4 | わざと 403 を出して、直す | **パーミッション**（だれに何を許すか） | ✅ | 読み取り権限を外して 403 | `ls -l` `chmod` `chown` `id` |
| L5 | 止まったサイトを戻す。再起動しても動かす | **サービス**（systemd） | ✅ | nginx を止めて「接続できません」 | `systemctl` `ps` `ss` |
| L6 | ログから原因を突き止める | **ログ** | ✅ | 設定の `;` を消して起動失敗 | `tail -f` `grep` `\|` `journalctl` `nginx -t` |
| **PJ1** | [Static Site Server](https://roadmap.sh/projects/static-site-server) | 自分で組む | — | — | `rsync` |

### 第2章 アプリを動かす

| # | タイトル（画面の言葉） | 新しく学ぶこと | 5問 | 🧪 壊してみる | 道具 |
| --- | --- | --- | --- | --- | --- |
| L7 | 掲示板アプリを手で起動して、投稿できるようにする | **プロセス**（動いているプログラム） | ✅ | SSH を切ると、アプリも止まる | `ps` `&` `jobs` `kill` `curl` |
| L8 | nginx の後ろにアプリをつなぐ | **リバースプロキシ**（入口から奥へ渡す） | ✅ | アプリを止めて 502 Bad Gateway | `proxy_pass` `curl -I` |
| L9 | アプリを専用ユーザーで動かす | **ユーザー管理**（root で動かさない） | ✅ | 専用ユーザーで DB ファイルに書けない | `useradd` `su` `sudo -u` `groups` |
| L10 | アプリが落ちても、自分で起き上がらせる | **unit ファイル**（サービスを自分で作る） | ✅ | `kill -9` で落として、戻ってくるのを見る | `systemctl` `kill -TERM` `kill -9` |
| L11 | 設定と秘密をコードから外に出す | **環境変数** | ✅ | 秘密のファイルをだれでも読める状態にする | `env` `export` `EnvironmentFile` `chmod 600` |
| **PJ2** | アプリを1から載せ直す（roadmap.sh に無いので、この教材で作る） | 自分で組む | — | — | — |

### 第3章 データを守る

| # | タイトル（画面の言葉） | 新しく学ぶこと | 5問 | 🧪 壊してみる | 道具 |
| --- | --- | --- | --- | --- | --- |
| L12 | 投稿の置き場を MySQL に分ける | **DB サーバー**（DB を別のプロセスにする） | ✅ | MySQL を止めて、画面に出るエラーを読む | `apt` `ss -tlnp` `mysql` |
| L13 | 毎晩、自動でバックアップを取る | **定期実行**（cron / systemd timer） | ✅ | DB を消して、バックアップから戻す | `mysqldump` `tar` `gzip` `crontab` |
| L14 | ディスクをいっぱいにして、助け出す | **ディスクとログの整理**（logrotate） | ✅ | 大きなファイルでディスクを溢れさせ、投稿できなくする | `df` `du` `find` `logrotate` |
| **PJ3** | [Log Archive Tool](https://roadmap.sh/projects/log-archive-tool) | 自分で組む | — | — | — |

### 第4章 サーバーを守る

| # | タイトル（画面の言葉） | 新しく学ぶこと | 5問 | 🧪 壊してみる | 道具 |
| --- | --- | --- | --- | --- | --- |
| L15 | パスワードでのログインを断る | **SSH の守り方**（sshd の設定・sudo の権限） | ✅ | 設定を間違えて、自分が締め出される（戻し方つき） | `sshd -t` `/etc/ssh/sshd_config` `visudo` |
| L16 | 使わない入口を閉じる | **ファイアウォール**（ufw / netfilter） | ✅ | アプリの 8000 番に外から直接つながる → 閉じる | `ufw` `ss` `curl` |
| L17 | セキュリティの更新を当て続ける | **パッチの適用**（自動更新・再起動の判断） | — | 更新が溜まった状態を見る | `apt list --upgradable` `unattended-upgrades` |
| **PJ4** | [SSH Remote Server Setup](https://roadmap.sh/projects/ssh-remote-server-setup) | 自分で組む | — | — | — |

### 第5章 調べる・直す・自動化する

| # | タイトル（画面の言葉） | 新しく学ぶこと | 5問 | 🧪 壊してみる | 道具 |
| --- | --- | --- | --- | --- | --- |
| L18 | 「サイトが重い」の原因を数字で見つける | **リソースの見方**（CPU・メモリ・負荷） | ✅ | CPU とメモリを食いつぶし、OOM Killer にアプリを殺させる | `uptime` `top` `free` `dmesg` `nice` |
| L19 | アクセスログから「だれが・何回」を数える | **テキスト処理**（パイプでつなぐ） | ✅ | — （集計の問いを自分で立てる） | `awk` `sort` `uniq -c` `cut` `wc` |
| L20 | デプロイを1コマンドにする | **シェルスクリプト** | ✅ | 途中で失敗しても先へ進んでしまう → `set -euo pipefail` で止める | 変数 `if` `for` 終了コード |
| **PJ5** | [Server Performance Stats](https://roadmap.sh/projects/server-stats) ＋ [Nginx Log Analyser](https://roadmap.sh/projects/nginx-log-analyser) | 自分で組む | — | — | — |
| **M2** | 部末パック | web1 を消して、何も見ずに PJ2 の状態まで作り直す | — | — | — |

- 各 PJ は解答を書きません。判定基準（コマンドの出力で自分で判定できる形）と「詰まったときの確認順」だけを出します
- 🔄 素材からの変更: roadmap.sh の PJ は DigitalOcean などの有料サーバーを前提にしています。この教材では Multipass の web1 を使います（費用 0 円）。ドメインの設定は第2部（DNS）に回します

---

## 5. 毎回の作り（roadmap-sh-django の §0.5・§0.6 を引き継ぐ）

| 決まりごと | 中身 |
| --- | --- |
| 1回の流れ | ① 今日できるようになること → ② 完成見本を触る → ③ 裏のやり取りを見る → ④ 分解して作り直す → ⑤ 画面で確かめる |
| 量 | 1回で新しく学ぶことは1つ。1回のチャンクは3つまで。1チャンクで打つコマンド・書く行は5行まで |
| 先に考える | 🤔 の問いは、必ずコマンドより前に置きます。形は「A / B を選ぶ」「図の番号」「〜したらどうなる？」の3つだけです |
| 書く段階 | 1回目は分解表を読んでから手で打つ → 2回目は穴埋め → 3回目以降は日本語の指示だけ |
| 分解 | 打ったコマンドや書いた設定は、1つも飛ばさずに 🔬 分解表で部品に分けます |
| 用語 | 「**専門用語**（英語表記）— かみくだいた言い方」の両方を書き、📇 用語カードを置きます |
| 図 | 毎回2枚以上（全体の中のいま ＋ やり取りの順番）。Mermaid で書きます |
| 詰まったら | 🩺 Q1 動いてる？（`systemctl status`）/ Q2 何て言ってる？（ログ）/ Q3 呼んだら返事は来る？（`curl -I`） |
| 実務の目 | 🏢 実務メモで「ミドル・シニアが現場で気をつけること」を1つ書きます（根拠の URL 付き。出せなければ書きません） |
| 終わり | ✏️ 自分で地図を描く・📝 ひとこと（`docs/notes.md` に貯める）・✅ できるようになったこと・⏭️ 次の問い |
| 動く図のページ | `docs/visual/server-inside.html`。サーバーの中（プロセス・ユーザー・ファイル・ポート・ログ）を回ごとに描き足し、成長の記録も置きます |
| 育っていく構成図 | `docs/visual/aws-map.html`。AWS の地図（A1〜A6）の構成図を回ごとに描き足します。**答え合わせ用**で、自分で draw.io に描いた後に開きます（`_prompt.md` §0.9.4） |
| 検証 | AI は Multipass で教材どおりに打ち、結果を `✅ 検証済み` で記録します。打てなかったものは `⚠️ 未実行` と確かめ方を書きます |

---

## 6. リポジトリ構成（第1部が終わったとき）

```text
roadmap-sh-infra/
├── README.md
├── app/                         ひとこと掲示板（AI が用意する。学習の対象ではない）
│   ├── manage.py                Django ＋ Django Ninja
│   ├── board/                   掲示板の API
│   └── static/index.html        画面
├── docs/
│   ├── _prompt.md               教材の作り方のルール
│   ├── _roadmap-linux-source.md roadmap.sh/linux の全トピック
│   ├── 00-plan.md               この計画
│   ├── _glossary.md             用語の逆引き（📇 用語カードを貯める。Django と同じ名前）
│   ├── 02-system-map.md         全体の地図（§3.2 の図を育てる）
│   ├── notes.md                 📝 ひとこと を貯める
│   ├── 01-linux/
│   │   ├── ch1/                 l01-ssh.md 〜 l06-log.md
│   │   ├── ch2/ 〜 ch5/
│   │   └── m2-pack.md
│   └── visual/
│       ├── server-inside.html   動く図のページ（Linux）
│       └── aws-map.html         育っていく構成図（AWS の地図。答え合わせ用）
├── samples/                     見本サーバーの設定（cloud-init。l02.yaml など）
├── diagrams/                    自分で描いた構成図（draw.io）
└── projects/                    PJ1〜PJ5
```

第2部以降は `docs/02-network/`、`docs/03-aws/` のように足していきます。

---

## 7. roadmap.sh/linux との対応表（全102トピック）

roadmap.sh の並び順で書きます。「扱わない」ものには理由を書きます。

| roadmap.sh の大項目 | トピック | 扱う場所 |
| --- | --- | --- |
| Navigation Basics | Basic Commands / Moving Files / Creating & Deleting Files | L1（歩く）・L3（作る・動かす） |
| Editing Files | Nano / Vim | L3（Nano が中心）。Vim は L15 で `visudo` を使うときに最低限の操作を覚える |
| Shell and Other Basics | Directory Hierarchy | L3 |
| | Command Path | L2（`which nginx`） |
| | stdout / stdin / stderr | L6（エラーがどこへ出るか）・L20 |
| | Environment Variables | L11 |
| | Command Help | L1（`man`、`--help`） |
| | Redirects | L3（`>` でファイルを作る）・L20 |
| | Super User | L2（`sudo`）・L15（sudo の権限を絞る） |
| Working with Files | File Permissions | L4 |
| | Copying and Renaming | L3 |
| | Soft Links / Hard Links | L8（nginx の `sites-enabled` はリンクでできている） |
| | Archiving and Compressing | L13（バックアップを `tar` と `gzip` で固める） |
| Text Processing | tail / grep / pipe | L6 |
| | head / wc / cut / sort / uniq / awk / tee | L19 |
| | paste / tr / join / split / nl / expand / unexpand | L19 で 📇 一覧だけ示す。実務で使う場面が少ないため手は動かさない |
| Server Review | Services Running | L5 |
| | Authentication Logs | L6（自分のログインの記録）・L15（知らない人のログイン失敗を見つける） |
| | Uptime and Load / Available Memory and Disk | L18・L14 |
| Process Management | Listing / Finding Processes / Killing Processes | L5・L7 |
| | Background / Foreground | L7（SSH を切るとアプリが止まる理由） |
| | Process Signals | L10（`TERM` と `KILL` の違い） |
| | Process Priorities | L18（`nice`） |
| | Process Forking | L7（📇。親プロセスと子プロセスを `ps` の木で見る） |
| User Management | Users and Groups / Create, Delete, Update | L9 |
| | Managing Permissions | L4・L9 |
| Service Management | Checking Service Status / Starting / Stopping | L5 |
| | Checking Service Logs | L6 |
| | Creating New Services | L10 |
| Package Management | Package Repositories / Finding & Installing / Listing Installed / Install, Remove, Upgrade | L2・L17 |
| | Snap | L2 で 📇（apt との違いだけ）。使わない |
| Disks and Filesystems | Filesystems / Mounts / Inodes / Swap | L14（`df` で見えるもの。inode が尽きて書けない、も見る）・L18（Swap） |
| | Adding Disks / LVM | ⏭️ **第3部（AWS）で回収**。EBS（AWS のディスク）を足すときに、本物のディスクで学ぶ |
| Booting Linux | Logs | L6 |
| | Boot Loaders | **扱わない**。クラウドでは自分で触らないため |
| Networking | SSH | L1・L15 |
| | File Transfer | PJ1（`rsync`）・L20 |
| | Netfilter | L16（ufw の裏で動いている仕組みとして） |
| | TCP/IP / Subnetting / Ethernet & ARP / DHCP / IP Routing / DNS Resolution | ⏭️ **第2部（ネットワーク基礎）** |
| Shell Programming | Literals / Variables / Conditionals / Loops / Debugging | L20 |
| Troubleshooting | netstat | L5（今は `ss` を使う。違いを 📇 で示す） |
| | ICMP / ping / traceroute / Packet Analysis | ⏭️ **第2部（ネットワーク基礎）** |
| Containerization | ulimits | L18（📇「Too many open files」が出たとき） |
| | cgroups | L10（📇 systemd がサービスを cgroup で囲んでいることを見る）。仕組みは roadmap-sh-docker P1-4 で済み |
| | Container Runtime / Docker | **済**（roadmap-sh-docker の P0・P1） |

扱わないもの・後へ回したものは、M3（`docs/99-uncovered.md`）に一次情報の URL と一緒に載せます。

---

## 8. 範囲外の予告

| 項目 | 扱わない理由 | 一次情報 |
| --- | --- | --- |
| ブートローダー・カーネルの起動の仕組み | クラウドでは自分で触らない | https://www.gnu.org/software/grub/manual/ |
| ディスクの追加・LVM | 第3部の EBS で、本物のディスクで扱う | https://docs.aws.amazon.com/ebs/ |
| ネットワークの仕組み（TCP/IP・DNS など） | 第2部で扱う | — |
| 設定管理ツール（Ansible など） | Terraform と DevOps の部で、必要なら扱う | https://docs.ansible.com/ |
| Kubernetes | このリポジトリでは扱わない（AWS の ECS を使う） | https://kubernetes.io/docs/ |

---

## 9. 実行順

```text
（承認）→ _prompt.md を作る → 環境準備（Multipass）を検証する   ← ここまで済み（2026-12-13）
_prompt.md に「AWS の地図」用の読み替えを足す
AWS の地図 A1〜A6                ← 構成図を読み書きできる・主なサービスを触った
app/ を用意する
Linux 第1章 L1〜L6 → PJ1         ← 章末で、次に何をするか決める
AWS 実践の M0 を作る → AWS 実践  ← 必要になったら Linux 第2〜5章・ネットワークなどを挟む

（挟むときの Linux の残り）
第2章 L7〜L11 → PJ2
第3章 L12〜L14 → PJ3
第4章 L15〜L17 → PJ4
第5章 L18〜L20 → PJ5 → M2 → M3（範囲外のまとめ）
```

---

## 10. 確定した判断

| # | 項目 | 決定 |
| --- | --- | --- |
| 1 | 練習するサーバー | Multipass（2026-12-13 決定）。入らなければ Lima |
| 2 | ペースと深さ | 木・金・日に1回。期間は決めない。ミドル・シニアに必要な深さまで学ぶ（2026-12-13 決定） |
| 3 | 題材 | アプリを1つ動かしてイメージできるようにする（2026-12-13 決定）。「ひとこと掲示板（Django ＋ Django Ninja ＋ SQLite → MySQL）」。第3部以降も同じアプリを使う（2026-12-13 決定） |
| 4 | 回の数 | 5章・20回 ＋ PJ1〜5 ＋ M2 で確定（2026-12-13）。第1章の後で、続けるか別の部を挟むかを見直す |
| 5 | Django 教材とのそろえ方 | (1) コミットは `見本:` → `教材:` の2つ（穴は web1 の状態なのでコミットにしない）(2) 用語集は `docs/_glossary.md` (3) 教材は `docs/01-linux/ch<章>/` に置く（2026-12-13 決定） |
| 6 | 進む順番 | **AWS の地図（A1〜A6）→ Linux 第1章 → AWS 実践**。残りは必要になったら挟む。AWS の地図では、毎回最後に主なサービスを1つ作って、動かして、消す（2026-12-19 決定。§0.1〜§0.3） |
| 7 | 毎回のアウトプット | すべての回の最後に 🛠️ アウトプット（自分で作って `projects/` に残す）を置く。roadmap.sh の projects に合う題材があれば使う（A2 EC2 Instance・A3 Bastion Host など）（2026-12-19 決定。`_prompt.md` §0.8） |
