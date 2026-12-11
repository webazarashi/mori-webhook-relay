---
name: 不具合の報告
about: 動かない・おかしい動きを報告する
labels: bug
---

> ⚠️ **本物の会話データ・要約・トークン・Webhook の URL や key・KV の ID は絶対に貼らないでください。**
> `pnpm run inspect` の出力を貼る場合は、`inspect-output/report.json`（本文を伏せたもの）だけにしてください。
> `inspect-output/raw-*.json` と `out/` には本物の会話が含まれます。それでも念のため、貼る前に内容を見直してください。

## 何が起きたか

## 期待した動き

## 再現手順

1.
2.

## 環境

- mori-webhook-relay のバージョン（コミット）:
- Node のバージョン（`node -v`）:
- Cloudflare のプラン（Free / Paid）:
- 変更した設定（`cloudflare.config.ts` の OVERRIDES など。値に個人情報が含まれないもの）:

## ログ（任意）

Cloudflare のダッシュボードの Worker のログ、または `/status` の結果。本文やトークンが含まれていないか確認してから貼ってください。
