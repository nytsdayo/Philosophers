# 03. 処理の流れ — Philosophers

現行 `submit/philo` の実行フローと、設計文書が想定するシミュレーションのフローを分けて示す。

```mermaid
flowchart TD
    A["起動 ./philo 引数..."] --> B["main: ph_argument_check(argc, argv)"]
    B --> C{"戻り値は PH_VALID_ARG か"}
    C -->|No| D["ph_print_error(エラーコード)<br/>EXIT_FAILURE で終了"]
    C -->|Yes| E["現行実装はここで正常終了<br/>（シミュレーション本体は未収録）"]
```

```mermaid
flowchart TD
    S["設計上の開始<br/>引数から人数と各時間を設定"] --> T["哲学者スレッドを人数分生成<br/>（detailed_design/philo_action.md）"]
    S --> M["監視スレッドを生成<br/>（detailed_design/monitor_act.md）"]
    T --> U{"両隣のフォークが取れるか"}
    U -->|取れた| V["食べる（time_to_eat）<br/>最終食事時刻を更新"]
    V --> W["フォークを戻す → 寝る（time_to_sleep）→ 考える"]
    W --> U
    U -->|取れない| U
    M --> X{"誰かが time_to_die を超過<br/>または全員が規定回数を完食"}
    X -->|Yes| Y["死亡／完了を出力して全体を停止"]
    X -->|No| M
```

## 手順説明

1. **現行の実行範囲**: `main` は引数チェックのみ。入力（引数）→ 検証 → 正常終了／エラー表示、が現在動く全範囲である。
2. **設計上の入力→処理**: 引数をパラメータ化し、哲学者スレッド群と監視スレッドを起動する想定（`basic_design/data_structure.md`, `dining_overview.md`）。
3. **設計上の出力**: 状態変化のログ出力。死亡判定と停止は監視スレッドが担う設計で、監視が状態をどう観測し、出力の競合をどう避けるかが `monitor_act.md` と `error_management.md` の論点になっている。
4. **エラー時分岐**: 引数異常はエラーコード体系（`ph_error.h`）で表現し、表示を `ph_print_error` に寄せる設計・実装になっている。
