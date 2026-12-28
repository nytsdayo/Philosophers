# Philosophers 解説資料

42Tokyo の課題 **Philosophers**（食事する哲学者の問題）の解説資料。このリポジトリは **設計先行** で進められたもので、`docs/` の設計文書が厚く、提出側 `submit/philo/` の実装は引数チェックまでが入っている段階である。実装を philo/ に集約した作り直し版は別リポジトリ Philosopher_2 にある（本ガイドはこのリポジトリの実物だけを扱う）。

## 目次

| ページ | 内容 |
|---|---|
| [01-overview.md](01-overview.md) | 目的・要件・提出物・使い方 |
| [02-architecture.md](02-architecture.md) | 設計文書と submit 実装の構成（Mermaid 図） |
| [03-flow.md](03-flow.md) | 設計上の処理の流れと、現行 main の流れ |
| [04-technologies.md](04-technologies.md) | 扱う技術の一覧 |
| [05-technology-guide.md](05-technology-guide.md) | 各技術の仕組み・使う理由・つまずきどころ |

## 課題概要

- テーマ: 円卓の哲学者全員が、両隣のフォーク（mutex）を取り合う古典的同期問題
- このリポジトリの主成果物は設計: `docs/design/mandatory/` の基本設計・詳細設計（監視スレッド `monitor_act.md` を含む）
- `submit/philo/` の `main` は現状 `ph_argument_check` とエラー表示まで。食事シミュレーション本体は未収録で、その実装版が Philosopher_2
