# SPORTS SCORE

7競技対応のスコア記録PWAです。GitHub Pagesで配信できます。

## 公開URL
https://mitsut2y-code.github.io/sports-score/

## 対応競技
- フットサル / サッカー
- 野球
- テニス / ピックルボール / パデル / スカッシュ

## 公開方法
GitHub Actions の Pages ワークフローが main ブランチへの push を検知して自動デプロイします。Settings → Pages → Build and deployment で Source を **GitHub Actions** にしてください。

## データ
試合データはブラウザの localStorage に保存されます。端末・ブラウザ間の同期はありません。ブラウザのサイトデータ削除で履歴が消えるため、必要に応じてCSVを保存してください。

## PWA
HTTPSで配信し、manifestとservice workerを使用します。初回アクセス後はキャッシュされた画面をオフラインで開けます。

## MVPの注意
競技ごとの詳細ルール（テニスのタイブレーク、ピックルボールのサーブ順、野球のアウト・走者、競技別タイマー等）は今後の実装対象です。現段階は基本スコア記録のMVPです。
