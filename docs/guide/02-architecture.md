# 02. 構成 — Philosophers

```mermaid
graph TD
    REQ["docs/requirements.md<br/>要件定義"] --> BASIC["docs/design/mandatory/basic_design/<br/>basic / data_structure / dining_overview<br/>error_management / philosopher_action"]
    BASIC --> DETAIL["docs/design/mandatory/detailed_design/<br/>argument_check / dining_section / error_handle<br/>monitor_act / philo_action"]
    NOTES["docs/Notes/<br/>design.md / pthread_create.md / pthread_mutex.md"] -.-> DETAIL
    DETAIL --> SUBMIT["submit/philo/（実装）"]
    SUBMIT --> MAIN["srcs/main.c<br/>main → ph_argument_check → ph_print_error"]
    MAIN --> AC["srcs/argument_check/ph_argument_check.c"]
    MAIN --> ERR["srcs/error/ph_print_error.c"]
    MAIN --> LIBPH["srcs/libph/<br/>ph_atol / ph_strlen / ph_putendl_fd"]
    HDR["submit/philo/includes/<br/>libph.h / argument_check.h / ph_error.h"] -.-> MAIN
    TEMP["temp/（作業中スケッチ）<br/>philosophers.c / set_params.c / get_time_stamp.c"] -.->|"初期検討"| DETAIL
```

## 構成要素と役割

| 領域 | ファイル | 役割 |
|---|---|---|
| 要件 | `docs/requirements.md` | 課題要件の整理 |
| 基本設計 | `docs/design/mandatory/basic_design/*.md` | 全体像、データ構造、食事の流れ、エラー管理、哲学者の行動 |
| 詳細設計 | `docs/design/mandatory/detailed_design/monitor_act.md` | 監視スレッド（monitor）の振る舞い設計。このリポジトリの中心テーマ |
| 詳細設計 | `.../philo_action.md`, `dining_section.md` | 哲学者スレッドの行動と食事区間の詳細 |
| 詳細設計 | `.../argument_check.md`, `error_handle.md` | 引数検証とエラー処理の設計 |
| 学習ノート | `docs/Notes/thread/pthread_create.md`, `pthread_mutex.md` | pthread / mutex の調査メモ |
| 実装（現行） | `submit/philo/srcs/main.c` | 引数チェックを呼び、異常なら `ph_print_error` で表示して失敗終了 |
| 実装（現行） | `submit/philo/srcs/argument_check/ph_argument_check.c` | 引数の個数・数値性を検証しエラーコードを返す |
| 実装（現行） | `submit/philo/srcs/error/ph_print_error.c`, `srcs/libph/*` | エラー表示と文字列・数値ユーティリティ |
| 作業中 | `temp/philo/srcs/*` | タイムスタンプ取得やパラメータ設定の初期スケッチ。提出物ではない |
