# my-infra

インフラエンジニアを目指して、さくらのVPS（大阪リージョン）で個人サーバーを構築・運用しています。構築して終わりではなく、監視・バックアップ・障害記録まで含めた「運用」を公開しているのがこのリポジトリです。Claudeを使って学びながら運用しています。

## 稼働状況

- 公開URL：https://onagadaiki-infra.com
- ステータスページ：https://onagadaiki-infra.betteruptime.com
- 稼働開始：2026年9月11日
- 監視：Better Stack で /healthcheck を3分間隔で監視（Caddy・Miniflux・PostgreSQL をまとめて確認）

## 構成（実装済み）

- さくらのVPS 2Gプラン（大阪リージョン）／ Ubuntu 24.04 LTS
- Docker Compose：Caddy（リバースプロキシ・HTTPS自動化）／ Miniflux 2.3.3 ／ PostgreSQL 16
- ファイアウォール：さくらのパケットフィルター（22/80/443のみ許可）＋ ufw（二重のフィルタリング）
- SSH：鍵認証のみ・rootログイン禁止、fail2ban で不正ログインを遮断
- 自動セキュリティ更新：unattended-upgrades
- バックアップ：VPS内に7日分、Cloudflare R2へ30日分を退避（scripts/backup.sh、docs/runbook.md）

## 進行中・予定

- Ansibleによる構成管理（手作業のセットアップをコード化する予定。完了したら上の「実装済み」へ移します）
- TerraformによるIaC（Phase 3で使う予定。.gitignoreに将来用として記載）
- Uptime Kumaによる自前監視の追加（バックアップ失敗の検知用。Ansible化の後に実施予定）

## 工夫点

- 通信フィルタをパケットフィルターとufwの二重にし、片方の設定ミスでも公開ポートが開かないようにした
- 監視は「サーバーが応答するか」だけでなく、アプリとDBまで含めた /healthcheck を見ることで、障害の切り分けをしやすくした
- 障害が起きたら継続時間と検知方法を記録し、ポストモーテム（振り返り）を残している

## 運用記録

計画停止・障害の記録は [docs/operations-log.md](docs/operations-log.md) を参照。

## 障害の記録

| 日付 | 事象 | 継続時間 | 検知方法 | ポストモーテム |
| --- | --- | --- | --- | --- |
| 2026-09-30 | 契約の利用停止によるサイト停止 | 3時間18分 | 監視アラート | [link](docs/postmortem/2026-09-30-payment-suspension.md) |
| 2026-10-22 | 事業者のメンテナンス | 26分 | 監視アラート | なし |
