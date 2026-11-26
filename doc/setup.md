# axum-totp-auth

Rust (Axum) + PostgreSQL による「パスワード + TOTP（Google Authenticator 等）」ログイン認証のサンプルです。
QR コードは `qrcode` クレートで生成します。

## 起動方法

```bash
cp .env.example .env
docker compose up -d        # PostgreSQL 起動
cargo run                   # マイグレーション自動実行 → http://127.0.0.1:3000
```

## 使い方

1. http://127.0.0.1:3000/register でユーザー登録
2. 表示された QR コードをスマホの Google Authenticator 等で読み取る
3. アプリに表示された 6 桁コードを入力して有効化
4. 以降は /login → パスワード → /login/otp → 6 桁コードでログイン

## 構成

| 機能 | 使用クレート |
|---|---|
| Web フレームワーク | axum 0.7 / axum-extra (Cookie) |
| DB | sqlx (PostgreSQL) |
| パスワードハッシュ | argon2 (Argon2id) |
| TOTP (RFC 6238) | totp-rs |
| QR コード生成 | qrcode (SVG 出力) |

## セキュリティ上の実装ポイント

- パスワードは Argon2id でハッシュ化
- OTP は前後 30 秒の時計ずれを許容、使用済みステップは再利用不可（リプレイ防止）
- OTP 入力は 1 セッション 5 回まで（超過でセッション破棄）
- パスワード認証後〜OTP 完了前は「pending_otp」状態で、保護ページに入れない
- 認証完了時にセッション ID を再発行（セッション固定化対策）
- Cookie は HttpOnly + SameSite=Lax（HTTPS 本番では COOKIE_SECURE=true）
- ユーザー不在時もダミーのハッシュ計算でタイミング差を軽減

## 本番運用前の推奨対応

- `totp_secret` をアプリ側の鍵（KMS 等）で暗号化して保存
- セッション ID を DB にはハッシュ（SHA-256）で保存
- ログイン試行のレート制限（例: tower-governor）、アカウントロック
- リカバリーコード（バックアップコード）の発行
- 期限切れセッションの定期削除
- HTTPS 化（リバースプロキシ等）
