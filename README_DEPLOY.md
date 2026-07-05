# HANASU — 配布・App Store申請 完全手順書

作成日: 2026-07-05 (JST)

このフォルダはそのまま「インストールできるアプリ」として機能するPWA（Progressive Web App）一式です。
さらに、Capacitorを使えば同じコードのままApp Store / Google Playに申請できます。

---

## 構成

```
hanasu-app/
├── index.html            … アプリ本体（単一ファイル完結）
├── manifest.webmanifest  … アプリ名・アイコン・起動設定
├── sw.js                 … Service Worker（オフライン対応）
└── icons/                … アプリアイコン（192/512/maskable/iOS用180）
```

---

## ルート1: 今日から使える「ダウンロードできるアプリ」（PWA・無料）

### Step 1. ホスティング（GitHub Pages・無料・10分）

1. https://github.com で新規リポジトリ作成（例: `hanasu`、Public）
2. このフォルダの中身4点（index.html / manifest.webmanifest / sw.js / icons/）をアップロード
3. リポジトリの Settings → Pages → Branch を `main` / `(root)` にして Save
4. 数分後 `https://<ユーザー名>.github.io/hanasu/` で公開される

※ HTTPSであることが必須（Service Worker・マイクの動作条件）。GitHub Pagesは自動でHTTPSです。
※ Netlify / Cloudflare Pages でも同手順で可。

### Step 2. 生徒・自分のスマホにインストール

- **iPhone (Safari)**: URLを開く → 共有ボタン → 「ホーム画面に追加」
  → ホームにHANASUアイコンが追加され、全画面のアプリとして起動。オフラインでも動作。
- **Android (Chrome)**: URLを開く → 「アプリをインストール」バナー or メニュー→「アプリをインストール」

学校での配布はこのルートが最速・無料・審査不要で、40人規模の探究ハウスなら
QRコード1枚で全員に配れます。

---

## ルート2: App Store正式掲載（Capacitor）

### 必要なもの
- Mac + Xcode（最新版）
- Apple Developer Program 登録（年額 99米ドル。日本円価格は為替で変動するため公式で要確認: https://developer.apple.com/jp/programs/）
- Node.js 18以上

### 手順（実測1〜2時間 + 審査数日）

```bash
# 1. プロジェクト作成
mkdir hanasu-native && cd hanasu-native
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/ios

# 2. Webアセット配置
mkdir www
# このフォルダの index.html / manifest.webmanifest / sw.js / icons/ を www/ にコピー

# 3. Capacitor初期化
npx cap init "HANASU" "jp.tomeikan.hanasu" --web-dir=www

# 4. iOSプロジェクト生成 → Xcodeで開く
npx cap add ios
npx cap open ios
```

### Xcode側の設定
1. Signing & Capabilities → 自分のTeamを選択
2. **Info.plist にマイク権限の説明を追加（必須・これがないと審査リジェクト）**
   - `NSMicrophoneUsageDescription` = 「発音判定のためにマイクを使用します」
   - `NSSpeechRecognitionUsageDescription` = 「発話内容の判定に音声認識を使用します」
3. App Icons に icons/ 内の画像をセット（1024x1024版はicon-512.pngを拡大生成）
4. Product → Archive → App Store Connectへアップロード

### 審査対策（ガイドライン4.2「最低限の機能性」）
「Webサイトをラップしただけ」と判定されないための実装済み要素:
- オフライン完全動作（Service Worker + ローカルデータ）
- 端末機能の活用（音声合成・音声認識・マイク）
- 永続的な学習データ（localStorage）
さらに通過率を上げる追加候補: ローカル通知（学習リマインダー）、
ウィジェット、ダークモード。必要になったら追加実装できます。

---

## ルート3: Android (Google Play)

```bash
npm install @capacitor/android
npx cap add android
npx cap open android   # Android Studioでビルド
```
Google Play Developer登録は初回25米ドル（買い切り）。

---

## 技術メモ

| 項目 | 実装 |
|------|------|
| データ保存 | localStorage（実機/PWA/Capacitor共通で動作） |
| 音声合成 | Web Speech API SpeechSynthesis（iOS Safari対応） |
| 音声認識 | SpeechRecognition（Chrome/Safari対応、非対応環境は自己評価モードに自動フォールバック） |
| オフライン | Service Worker cache-first（初回アクセス後は完全オフライン動作） |
| SRS | SM-2アルゴリズム（Anki同系統） |

## 既知の制約（正直な申告）
- iOSのPWAはプッシュ通知に制約あり（iOS 16.4以降でWeb Push対応、ただしホーム画面追加後のみ）
- 音声認識の精度は端末・OS依存。iOS実機ではSFSpeechRecognizer経由となり精度は良好
- localStorageはユーザーが「Safariの履歴とデータを消去」すると消える。
  本格運用時はCapacitor Preferences プラグインへの移行を推奨
