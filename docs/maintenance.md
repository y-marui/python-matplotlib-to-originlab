---
description: docs/architecture.md をローカル LLM で更新するためのプロンプト集と、その出力を確認して保存する運用
---

# Docs Maintenance

`docs/` ファイルをローカル LLM でメンテナンスするためのプロンプト集。

---

## Updating architecture.md

```
docs/architecture.md の更新案を作成してください。

手順：
1. プロジェクトのディレクトリ構造を確認する（ls -la、各サブディレクトリの __init__.py / app.py 等）
2. 各パッケージのエントリーポイントと主要な依存関係を把握する
3. 既存の docs/architecture.md を読む
4. 以下のフォーマット仕様に沿った更新案を、根拠となるファイルパスとともに出力する（ファイルへの保存はしない）

フォーマット仕様：
- ## Overview: プロジェクト全体像を3行以内
- ## Entry Points: 主要エントリーポイントのパスと説明
- ## Directory Structure: ディレクトリと役割のテーブル
- ## Data Flow: ASCII アートでデータフロー
- ## Key Dependencies: 主要ライブラリと用途のテーブル
- ## Platform Notes: プラットフォーム固有の制約

```

> 上記の出力は更新案であり、主担当 AI が根拠と実ファイルを照合し、確認済みの内容だけを保存する。
