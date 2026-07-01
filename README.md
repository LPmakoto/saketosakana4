# 酒と肴 LP（元レイアウト版）— Vercel 公開用一式

このフォルダの中身を Vercel にデプロイすれば、そのまま静的サイトとして公開できます。
（GitHub Pages 版とは別構成の「左右交互レイアウト版」です）

```
（プロジェクト直下）
├── index.html              ← LP本体（41KB・画像は外部参照／base64なし）
├── vercel.json             ← クリーンURL + セキュリティ/キャッシュヘッダ
├── robots.txt
├── sitemap.xml
├── favicon.png             （64×64）
├── apple-touch-icon.png    （180×180）
└── images/                 ← WebP画像一式 + ogp.webp
```

ビルド工程は不要です。Vercel は静的ファイルをそのまま配信します（Framework Preset は「Other」）。

---

## デプロイ方法（いずれか1つ）

### A. ドラッグ&ドロップ（最も簡単・Git不要）
1. https://vercel.com にログイン。
2. このフォルダを **Vercel CLI なしで** 公開する場合は、フォルダごと zip 解凍した状態で
   ダッシュボードの **Add New… → Project → Deploy** のドロップ領域に**フォルダを**ドロップ。
   （Framework Preset は自動で "Other"／Output 設定は不要）

### B. Vercel CLI
```bash
npm i -g vercel
cd このフォルダ
vercel          # プレビュー公開（URLが発行される）
vercel --prod   # 本番公開
```
初回はログインと「どのスコープに置くか」を聞かれるだけで、設定はほぼEnterで進めます。

### C. Git連携（継続運用向け）
1. このフォルダを GitHub/GitLab 等のリポジトリに push。
2. Vercel の **Add New… → Project → Import** でそのリポジトリを選択。
3. Framework Preset「Other」、Root Directory はこのフォルダの場所、Build/Output は空のまま **Deploy**。
   以後は push するたびに自動デプロイされます。

公開後、`https://プロジェクト名.vercel.app/` でアクセスできます。

---

## 公開前/直後にやること（2つ）

### 1. ドメイン（URL）を置き換える
仮に `example.com` を入れてあります。**OGP・canonical・sitemap が正しい絶対URLになるよう**、
最終的な公開URL（`xxxx.vercel.app` または独自ドメイン）に置換してください。
登場箇所は **index.html / robots.txt / sitemap.xml** の3ファイルです。

```bash
# 例: 公開URLが saketosakana.vercel.app の場合
grep -rl 'example.com' . | xargs sed -i 's#https://example\.com#https://saketosakana.vercel.app#g; s#example\.com#saketosakana.vercel.app#g'
```

> 独自ドメインを使う場合は Vercel の **Project → Settings → Domains** で追加し、
> DNS を指示どおり設定。HTTPS は自動付与されます。

### 2. Google Analytics を有効化する（任意）
`index.html` の `<head>` に GA タグを**コメントアウト状態**で入れてあります。
測定するなら `G-XXXXXXXXXX`（2か所）を実IDに置換し、`<!--` 〜 `-->` を外してください。
フッターの「Google Analytics 利用」告知文はご要望により削除しています。GAを有効化する場合は、
運用方針に応じて告知文やプライバシーポリシーを別途ご用意ください。

---

## vercel.json について

- `cleanUrls`: `/index.html` を `/` に正規化。
- セキュリティヘッダ: `X-Content-Type-Options: nosniff`／`X-Frame-Options`／`Referrer-Policy`／
  `Strict-Transport-Security`（HTTPS強制・1年）。チェックリストの「サーバー側ハードニング」に相当。
- 画像は1年の長期キャッシュ（`immutable`）。ファイル名が変わらない限り再ダウンロードされません。

> CSP（Content-Security-Policy）は Google Fonts / GA を使う構成だと誤設定で表示が壊れやすいため、
> あえて入れていません。必要なら許可元を明示して慎重に追加してください。

---

## チェックリスト対応状況

**反映済み:** WebP化（写真 約38%軽量）＋表示サイズへリサイズ＋意味のあるファイル名／base64排除・外部ファイル化（本体41KB）／FV画像 `preload`+`fetchpriority`・画面外は `loading="lazy"`／フォント `preconnect`／`lang="ja"`・`charset`/`viewport` 先頭・`title`/`description`／favicon・OGP・Twitterカード・canonical（絶対URL）／robots.txt・sitemap.xml／GAタグ枠（告知文はご要望により削除）／外部リンク `rel="noopener"`・混在コンテンツなし・機密情報なし・`noindex`なし／vercel.json でセキュリティヘッダ。

**公開後に手動で:** URL置換・GA有効化（上記）／Google Search Console 登録＆ sitemap 送信／スマホ実機確認／SNSのOGPデバッガ確認／地図画像の四辺・四隅の確認。

---

## ローカル確認
```bash
cd このフォルダ
python3 -m http.server 8000   # → http://localhost:8000/
```
