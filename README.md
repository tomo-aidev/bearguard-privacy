# BearGuard Legal Pages (Cloudflare Pages)

熊よけホーン / Bear Repellent Horn アプリの法的情報ページです。

## 構成

| ファイル | 内容 |
|---------|------|
| `index.html` | ハブページ（言語選択・ナビゲーション） |
| `privacy.html` | プライバシーポリシー（8言語） |
| `terms.html` | 利用規約（8言語） |
| `support.html` | サポート / FAQ（8言語） |
| `assets/style.css` | 共通スタイル |
| `_headers` | Cloudflare セキュリティヘッダー |
| `_redirects` | 旧URLからのリダイレクト |

## 対応言語

日本語 / English / 简体中文 / 한국어 / Français / Deutsch / Español / Русский

## 法令準拠

法務担当AIエージェントによるレビュー済み。以下の法令に対応：

- **GDPR** / **UK GDPR**（第27条(2)(a)例外に基づくEU代理人不選任の根拠を明記）
- **CCPA / CPRA**（カリフォルニア州）
- **APPI**（日本 個人情報保護法）
- **COPPA**（米国児童プライバシー）
- **PIPL**（中国個人信息保護法）
- **PIPA**（韓国個人情報保護法）
- **ロシア連邦法 152-ФЗ**
- **Apple App Store Review Guidelines 5.1**
- **Google Play Developer Policy**
- 各国消費者法（フランス消費法典、ドイツBGB、スペインRDL 1/2007、EU指令2011/83等）

## Cloudflare Pages デプロイ手順

### 1. Cloudflare Pages プロジェクト作成

1. [Cloudflare Dashboard](https://dash.cloudflare.com/) にログイン
2. 左サイドバー → **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**
3. GitHub を認証 → `tomo-aidev/bearguard-privacy` リポジトリを選択
4. ビルド設定：

   | 項目 | 値 |
   |------|-----|
   | Production branch | `main` |
   | Framework preset | `None` |
   | Build command | （空欄） |
   | Build output directory | `/` |

5. **Save and Deploy** をクリック

### 2. デプロイ

`main` ブランチにプッシュすると自動デプロイされます。
初回デプロイ後、`<project-name>.pages.dev` の URL が発行されます。

### 3. カスタムドメイン（オプション）

Cloudflare Pages プロジェクト → **Custom domains** → **Set up a custom domain** で任意のドメインを設定可能。

### 4. App Store Connect / Google Play Console の URL 更新

デプロイ完了後、以下を新しい URL に変更：

- App Store Connect → アプリ情報 → プライバシーポリシーURL / サポートURL
- Google Play Console → ストアの掲載情報 → プライバシーポリシーURL / サポート用メール等

## 更新方法

1. このリポジトリをローカルに clone
2. 必要なファイルを編集
3. `git commit` → `git push origin main`
4. Cloudflare Pages が自動デプロイ

## 連絡先

- Email: getonnews@gmail.com
- Developer: Tomohiko Saitoh
