# 01. 概要 — Philosophers

## 目的

食事する哲学者の問題を通して、スレッドと mutex による競合制御・デッドロック回避・監視（死亡判定）を学ぶ課題。このリポジトリでは、コードより先に要件と設計を文書化する進め方が取られている。

## 要件（課題として設計対象になっているもの）

- 実行形式: `./philo <number_of_philosophers> <time_to_die> <time_to_eat> <time_to_sleep> [number_of_times_each_philosopher_must_eat]`
- 哲学者は「フォークを取る → 食べる → 寝る → 考える」を繰り返し、状態変化をタイムスタンプ付きで出力する
- 最後に食べてから `time_to_die`（ms）を超えた哲学者は死亡し、シミュレーションは停止する
- フォークは隣同士で共有され、同時に両方取れたときだけ食べられる
- 引数は正の数値として検証する（`submit/philo/srcs/argument_check/ph_argument_check.c`、戻り値は `ph_error.h` のエラーコード）

## 提出物（このリポジトリの実物）

- `docs/requirements.md` — 要件定義
- `docs/design/mandatory/basic_design/` — `basic.md`, `data_structure.md`, `dining_overview.md`, `error_management.md`, `philosopher_action.md`
- `docs/design/mandatory/detailed_design/` — `argument_check.md`, `dining_section.md`, `error_handle.md`, `monitor_act.md`, `philo_action.md`
- `docs/Notes/` — pthread / mutex の学習ノート（`thread/pthread_create.md`, `thread/pthread_mutex.md` など）
- `submit/philo/` — 提出側ディレクトリ。`Makefile`（成果物名 `philo`）、`includes/`（`libph.h`, `argument_check.h`, `ph_error.h`）、`srcs/`（`main.c`、引数チェック、エラー表示、libph ユーティリティ）
- `temp/` — 作業中ファイル（初期スケッチ `main.c`, `get_time_stamp.c`, `philosophers.c`, `set_params.c`）

## 使い方（現行 submit の範囲）

```sh
cd submit/philo && make
./philo 5 800 200 200        # 現在は引数チェックを通過して終了する
./philo abc                   # ph_print_error でエラーコードに応じた表示
```

食事シミュレーションを実行したい場合は Philosopher_2 リポジトリの実装を使う。
