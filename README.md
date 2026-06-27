# Lucky Route MVP Mockup

九星気学を使った吉方位チェックインアプリ「Lucky Route」のMVPモックアップです。

LINE/LIFF風の画面体験として、今日の吉方位、GPSチェックイン、コイン・称号・画像報酬、外部サービス導線、KPI確認の流れを1つの静的HTMLで確認できます。

## ファイル構成

```text
.
├── index.html
├── netlify.toml
├── README.md
└── .gitignore
```

## ローカル確認

`index.html` をブラウザで開くと確認できます。ビルドは不要です。

## Netlify設定

このリポジトリは静的HTML構成です。

- Build command: 空欄
- Publish directory: `.`

`netlify.toml` にも同じ設定を入れているため、Netlifyが自動で読み取れます。

## GitHub公開手順

1. GitHubで新しいリポジトリを作成します。
2. このフォルダで以下を実行します。

```powershell
git add .
git commit -m "Add Lucky Route MVP mockup"
git branch -M main
git remote add origin https://github.com/HidekiWataguchi/lucky-route-mvp.git
git push -u origin main
```

Gitで `detected dubious ownership` と表示された場合は、先に以下を実行します。

```powershell
git config --global --add safe.directory "C:/Users/hide-w/OneDrive - lpaoffice/ドキュメント 1/九星気アプリ開発"
```

すでに `origin` が設定済みの場合は、`git remote add origin ...` の代わりに以下を使います。

```powershell
git remote set-url origin https://github.com/HidekiWataguchi/lucky-route-mvp.git
```

## Netlify公開手順

1. Netlifyにログインします。
2. `Add new site` から `Import an existing project` を選びます。
3. GitHubを接続し、このリポジトリを選びます。
4. Build command は空欄、Publish directory は `.` のままにします。
5. `Deploy` を押します。

初回デプロイ後、GitHubへpushするたびにNetlifyが自動で再デプロイします。

## MVPで表現している範囲

- LINE/LIFF風起動
- 初回登録
- 生年月日から九星を使う前提の導線
- 今日の吉方位表示
- GPSチェックイン
- コイン、称号、画像報酬
- マイページ
- 報酬一覧
- 外部サービス案内
- 基本管理画面
- 通知
- KPI確認

## 初期MVPでは扱わないもの

- チャット
- フレンド機能
- AI提案
- ガチャ
- 課金
- 店舗管理
- 自治体連携

## 重要KPI

- 初回チェックイン率
- 7日後継続率
- 週次チェックイン数
- 外部導線CTR
