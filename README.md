# Portfolio | hirotaka0412

[GitHubプロフィール](https://github.com/hirotaka0412)

AIエージェント、Webアプリケーション、ロボット制御を中心に開発に取り組んでいます。
Pythonを用いたバックエンド開発やAIの活用に加え、Webインターフェースの実装、クラウドへのデプロイ、ハードウェアとの通信を経験しました。

## 制作物一覧

| プロジェクト | 概要 | 主な使用技術 |
| --- | --- | --- |
| [GitHubリポジトリ理解エージェント](#1-githubリポジトリ理解エージェント) | GitHubのコードや構成を調査・説明するAIエージェント | Python, Google ADK, Gemini, A2A, FastAPI, React |
| [手の動きでEV3を操作するシステム](#2-手の動きでev3を操作するシステム) | カメラによる手の認識とロボットのリアルタイム制御 | Python, MediaPipe, OpenCV, TCP/IP |
| [神戸活 授業資料閲覧サイト](#3-神戸活-授業資料閲覧サイト) | EV3の教材を閲覧し、AIに質問できる学習支援サイト | Python, TypeScript, JavaScript, Gemini, Cloudflare Workers |

## 1. GitHubリポジトリ理解エージェント

[ソースコード・詳細](https://github.com/hirotaka0412/github-repo-agent) ｜ [デモ動画](https://github.com/hirotaka0412/github-repo-agent/issues/1#issue-6297599995) ｜ [Webアプリ（共通認証あり）](https://gitlearn-sna2kumn6a-an.a.run.app)

公開GitHubリポジトリのURLと質問を入力すると、AIがリポジトリの概要、ディレクトリ構成、コードの処理内容などを調査し、利用者に説明するWebアプリです。Kaggleの「5-Day AI Agents Intensive Course with Google」で学んだ内容を応用し、独自のプロジェクトとして開発しました。

### 実装した機能と工夫

- **GitHub APIとAIの連携** — READMEやディレクトリ構成、コード本文を取得し、回答に必要な情報をエージェントが選択して調査するように設計しました。
- **複数のエージェントの連携** — 親エージェントとコード調査用エージェントを分け、A2A（Agent-to-Agent）プロトコルで連携させています。コード調査では参照するコミットを固定し、根拠となるファイルや未確認事項を回答に反映する設計です。
- **Webアプリ化とデプロイ** — Reactで入力・回答画面を作成し、FastAPIを介してAIエージェントを実行します。DockerとCloud Runを使用し、共通認証を備えたWebアプリとして公開しました。
- **評価と改善** — ADKのEval setを使用して、質問に応じたツールの選択や回答を評価しました。Web版では質問ごとにセッションが作られるため、今後は会話履歴を継続できるよう改善する予定です。

```mermaid
flowchart LR
    U[利用者] --> F[React]
    F <--> B[FastAPI]
    B <--> R[親エージェント]
    R <-->|A2A| C[コード調査エージェント]
    R <--> G[GitHub API]
    C <--> G
    R <--> M[Gemini API]
    C <--> M
```

**使用技術**　Python · Google Agent Development Kit（ADK） · Gemini API · GitHub API · A2A · FastAPI · React · Vite · Docker · Google Cloud Run

### 実装時の課題と解決策

- **ローカル環境からクラウド環境への移行** - ADK Webを使用してローカル環境で動作するエージェントを作成できたものの、外部ユーザーが利用できるWebアプリケーションとして公開するには、別途システムを構築する必要がありました。そこで以下の
  - Streamlit + Render
  - Cloudflare Workers
  - React + FastAPI + Google Cloud Run

の３つの選択肢からReactとFastAPIによるフロントエンド・バックエンド分離構成を採用しました。これにより、AIエージェントをAPI経由で利用できるシステムへと拡張することに成功しました。

## 2. 手の動きでEV3を操作するシステム

[ソースコード・実行方法](./mediapipe_ev3/README.md) ｜ [デモ映像（MP4・18秒）](./mediapipe_ev3/demo.mp4) ｜ [動作判定](./mediapipe_ev3/hand_motion.py) ｜ [テストコード](./mediapipe_ev3/tests/test_control.py)

PCのカメラで手の位置と形を認識し、LEGO MINDSTORMS EV3を操作するシステムです。画面上の上下左右に手を置くことで前進・後退・旋回ができ、手を握るか中央に戻すことで停止します。

### 実装した機能と工夫

- **リアルタイムの手認識** — MediaPipeとOpenCVを使い、手のランドマークから手の中心位置と握りの状態を判定します。停止領域と現在の指令を画面に表示し、操作の状態を確認できるようにしました。
- **PCとEV3の通信** — 画像認識をPCで実行し、EV3にはBluetoothのIP接続上のTCP通信で動作指令を送信する構成にしました。
- **通信障害時の停止処理** — 手の消失や通信の切断、約0.5秒の指令途絶時などに停止処理を行う仕組みを実装しました。
- **テスト可能な設計** — 動作判定、カメラ処理、通信・モーター制御を分離しています。EV3未接続でもプレビューを利用でき、模擬座標とローカル通信による7件のユニットテストを実施しています。

```mermaid
flowchart LR
    A[カメラ] --> B[PC：手の認識・動作判定]
    B -->|Bluetooth接続上のTCP通信| C[EV3：指令受信]
    C --> D[左右のモーター]
```

**使用技術**　Python · MediaPipe · OpenCV · ev3dev / ev3dev2 · Bluetooth · TCP/IP · unittest

### EV3をpythonで動かすための環境構築
LEGO MINDSTORMS EV3は本来公式で配布されているソフトウェアをもとにブロックプログラミングで動作する構成なのでlinuxベースのOSであるev3dev<https://www.ev3dev.org/?utm_source=chatgpt.com>をmicroSDにインストールさせています。そうすることでEV3のpythonを用いた制御を行うライブラリ`ev3dev`を使用した制御が可能になります。PCとEV3の接続はbluetoothとUSBの2通りで成功しています。全体のシステム構成は以下の通りです。

```mermaid
flowchart TD
    A[PCのVS CodeでPythonコードを作成] --> B[PC上でファイルを保存]
    B -->|SCP| C[EV3へファイルを転送]
    C -->|SSH| D[EV3へログイン]
    D --> E[Pythonコードを実行]
    E --> F[モーター・センサーの制御]
```
### 実装時の課題と解決策
- **PCとEV3の接続** - Bluetooth接続の失敗やSSH接続時のホスト名解決エラーに直面し、表面上は接続できているはずなのに動作しないという状況が発生した。そこでターミナルからBluetoothによるIP通信環境を構築し、SSHによる遠隔操作を実現した。

## 3. 神戸活 授業資料閲覧サイト

[ソースコード・教材](https://github.com/hirotaka0412/kobe_katsu_projects) ｜ [資料閲覧サイト](https://hirotaka0412.github.io/kobe_katsu_projects/)

神戸活で講座のアシスタントを務め、システム開発や教材・授業資料の作成を担当しています。活動で使用するEV3の授業資料や制作物を整理し、ブラウザから参照できる学習支援サイトを開発しました。PythonによるEV3の操作やセンサー、ハンドトラッキングについて段階的に学べる資料を掲載しています。

### 実装した機能と工夫

- **教材サイトの自動生成** — 日付別のフォルダにMarkdown・PDF・ZIP資料を追加すると、Pythonのビルド処理で資料一覧や閲覧ページを生成できるようにしました。
- **教材に基づくAI質問機能** — Gemini APIを利用し、閲覧中の教材について質問できます。Markdownの選択文章を添付する機能やPDF資料を文脈にした回答機能を備えています。
- **公開・運用への対応** — GitHub ActionsによるGitHub Pagesへの自動デプロイと、Cloudflare WorkersによるAPIの実装を行いました。Turnstile認証、利用回数の制限、APIキーのサーバー側管理を取り入れています。

**使用技術**　Python · JavaScript · TypeScript · HTML / CSS · Gemini API · Cloudflare Workers · Cloudflare Turnstile · GitHub Pages · GitHub Actions

## 技術スタック

| 分野 | 経験した技術 |
| --- | --- |
| プログラミング言語 | Python, JavaScript, TypeScript |
| AI・画像認識 | Google ADK, Gemini API, MediaPipe, OpenCV, A2A |
| Web開発 | FastAPI, React, Vite, HTML, CSS |
| クラウド・運用 | Docker, Google Cloud Run, Cloudflare Workers, GitHub Pages, GitHub Actions |
| 通信・ロボット制御 | GitHub API, TCP/IP, Bluetooth, SSH, EV3, ev3dev |
| テスト・評価 | unittest, ADK Eval set, Vitest |
