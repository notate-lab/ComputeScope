# GPUシミュレーション

GPUシミュレーションには、GPUの実行構造、LLM推論ワークロード、並列化方式のスケーリング特性をブラウザー上で検討するための4つのシミュレーターが含まれている。

4つは関連するテーマを扱っているが、分析の目的は同じではない。最初の3つはGPU実行分析を段階的に詳細化する構成であり、**Parallel Scaling** はTP・PP・DPの並列化方式を比較する独立したシミュレーターである。

いずれもブラウザー内で動作する。表示される実行時間やリソース量は、簡略化したモデルに基づくシミュレーション結果であり、実GPUでの測定値や性能保証を示すものではない。

## シミュレーターの選択

| シミュレーター | 主な問い | 設定する項目 | 分析・確認できる内容 |
|---|---|---|---|
| [GPU Execution Observatory](execution-observatory/gpu_execution_observatory.html) | GPUごとの実行時間は、どの処理に費やされているか | TP / PP / DP / Hybrid、GPU数、バッチ・トークン長、投入間隔、通信、負荷不均衡、パイプライン段数 | GPU間で同期した実行タイムライン、Compute、Communication、明示的なWait、Idle、Wall Time、GPU Time。プロファイラートレースの読み込みにも対応 |
| [GPU Execution Observatory — Hardware & LLM Profiles](execution-observatory-profiles/gpu_execution_observatory_profiles.html) | GPUとLLMの代表的なプリセットによって、実行シナリオはどう変わるか | GPU世代・モデル、LLMワークロードプロファイル、重み精度、変更可能なワークロード設定 | 基本版と同じ実行分析・トレース分析に、ハードウェアとワークロードのプリセットを追加 |
| [GPU Execution Observatory — Independent Model & Workload Profiles](execution-observatory-workload-profiles/gpu_execution_observatory_workload_profiles.html) | モデル構造、コンテキスト容量、サービング条件は、推論演算量の推定にどう影響するか | GPU、モデル構造、コンテキストウィンドウ、サービングワークロード、重み精度、実行条件 | Prefill / Decode別のFLOPsとフェーズ時間の推定、メモリー推定、並列実行スケジュール、GPU実行タイムライン |
| [GPU Parallel Scaling](parallel-scaling/gpu_parallel_scaling_simulator.html) | GPU数やワークロード特性を変えたとき、TP・PP・DPはどう異なるか | 2 / 4 / 8 / 16 GPU、モデル形状プリセット、トークン長分布、VRAM容量、通信遅延、最適化の有無 | 各方式の実行タイムライン、完了時間の推定、実効計算効率、GPU当たりVRAM、理想条件との差から推定した改善余地 |

プロファイラートレースの読み込みと可視化に対応しているのは、**GPU Execution ObservatoryとGPU Execution Observatory — Hardware & LLM Profilesの2つ**である。Hardware & LLM Profilesは基本版のトレース読み込み機能を引き継いだうえで、GPU世代・GPUモデル・LLMワークロード・重み精度のプリセットを追加している。Independent Model & Workload ProfilesとGPU Parallel Scalingは、プロファイラートレースの読み込みには対応していない。

## 4つのシミュレーターの違い

### 1. GPU Execution Observatory — 実行構造とトレースの分析

[シミュレーターを開く](execution-observatory/gpu_execution_observatory.html) · [README](execution-observatory/README.md)

GPU実行を分析する基本版である。Tensor Parallelism（TP）、Pipeline Parallelism（PP）、Data Parallelism（DP）、またはHybrid TP × DPの簡略化されたスケジュールを生成し、GPUごとの処理状況を同期したタイムラインとして表示する。

特徴は、**シミュレーションによるスケジュール生成と、実行トレースの読み込み・分析を組み合わせていること**である。モデル化したワークロードを試すだけでなく、対応するChrome Trace Event JSON、PyTorch Profiler JSON、JSONL / NDJSON、CSVを読み込み、イベントの時間区間を確認できる。

どのGPUが計算中なのか、通信中なのか、依存関係の解消を待っているのか、あるいはIdleなのかを把握し、それらがGPU間でどのように関係するかを調べる場合に適している。トレース読み込み時には、認識されたイベントで覆われていない時間の空白と、明示的にIdleと判定された区間を区別する。

### 2. Hardware & LLM Profiles — プリセットによるシナリオ設定

[シミュレーターを開く](execution-observatory-profiles/gpu_execution_observatory_profiles.html) · [README](execution-observatory-profiles/README.md)

基本版のObservatoryに、GPU世代、GPUモデル、LLMワークロード、重み精度を選択するプリセットを追加したものである。プリセットを適用すると、VRAM容量、通信オーバーヘッド、バッチサイズ、トークン長などの初期条件が設定される。設定値はその後も変更できる。

最大の違いは、**モデルとサービングに関する前提条件が、LLMワークロードプロファイルとしてまとめられていること**である。代表的なシナリオを起点に分析を始めやすい一方、プリセット値は特定モデルの実測特性でも、あらゆる環境に共通するワークロード定義でもない。

GPUとLLMの想定条件を一から入力せずに、実行パターンを比較したい場合に適している。基本版と同じく、シミュレーションによるスケジュール生成とプロファイラートレースの読み込みに対応する。

### 3. Independent Model & Workload Profiles — 推論演算量の推定

[シミュレーターを開く](execution-observatory-workload-profiles/gpu_execution_observatory_workload_profiles.html) · [README](execution-observatory-workload-profiles/README.md)

この版では、混同すべきでない複数の条件を独立して設定できる。

- **GPUハードウェア：** 代表的なGPU世代とモデル。
- **モデル構造：** DenseまたはMoEのパラメーター構成。
- **コンテキストウィンドウ：** 実際のリクエスト長とは分けて扱う、設定上のコンテキスト容量。
- **サービングワークロード：** Chat、RAG、コード生成、長文要約、高スループット、低レイテンシなどのトラフィック条件。
- **重み精度：** BF16 / FP16、FP8、INT4のメモリー容量とスループットに関する前提。

従来のモデル別Compute Factorに代えて、簡略化した推論演算量の推定を導入している。PrefillとDecodeを分け、パラメーター演算とAttention演算に基づくFLOPsを算出する。さらに、実効計算スループットとメモリー帯域の仮定を用いるRoofline型の近似によって各フェーズの所要時間を推定し、その後、選択した並列化方式のスケジュールに反映する。

単に実行スケジュールの配置を見るだけでなく、**モデル形状やリクエスト特性が推論演算量にどう寄与するか**を調べたい場合に適している。Observatory系3種類の中で、ワークロードと推論演算のモデル化を最も詳細に扱う。

ただし、すべてのモデル構造、最適化されたAttentionカーネル、ランタイムの挙動、通信トポロジー、実測GPU性能を再現するものではない。計算式と制約については、この版のREADMEを参照すること。

### 4. GPU Parallel Scaling — 並列化方式の比較

[シミュレーターを開く](parallel-scaling/gpu_parallel_scaling_simulator.html)

このシミュレーターは、Observatory系とは異なる観点から分析する。選択したGPU数とワークロード条件に基づき、**Tensor Parallelism（TP）、Pipeline Parallelism（PP）、Data Parallelism（DP）**を横並びで比較する。モデル形状のプリセット、リクエスト長の分布、GPU当たりのVRAM上限、通信遅延の仮定、最適化の有無を設定できる。

主な出力は、方式ごとの実行タイムライン、完了時間の推定、実効計算効率、GPU当たりのVRAM使用量、理想化した基準条件に対する改善余地である。タイムラインを通じて、TPの通信待ち、PPのパイプラインバブル、DPの負荷不均衡などの違いを視覚的に比較できる。

Observatory系のようなプロファイラートレースの読み込みや、4方式を対象とした同期イベント分析のインターフェースは備えていない。独自の簡略化されたスケジューリング仮定に基づく比較であり、Observatoryの結果とは分けて解釈する必要がある。

GPU数、モデル形状、トークン長のばらつき、通信条件によって、3つの並列化方式の特性がどう変わるかを手早く比較したい場合に適している。

## 4つの関係と推奨する利用順序

これらは相互に補完するツールであり、同一ベンチマークの4種類の実装ではない。

1. **GPU Execution Observatory**で基本的な実行タイムラインを確認し、Compute、Communication、Wait、Idleの意味とGPU間の関係を把握する。
2. **Hardware & LLM Profiles**で代表的なGPUとLLMのプリセットを使い、条件設定を効率化して実行パターンを比較する。
3. **Independent Model & Workload Profiles**でモデル構造、コンテキスト容量、サービング条件を独立して変え、Prefill / Decodeの演算量を確認する。
4. **GPU Parallel Scaling**でGPU数やワークロード条件を変えながら、TP・PP・DPを並列化方式の観点から比較する。

実際の実行から取得したプロファイラートレースは、**GPU Execution ObservatoryまたはGPU Execution Observatory — Hardware & LLM Profilesのどちらでも読み込んで可視化できる**。後者は基本版のトレース機能を維持しながら、各種プリセットを追加した版である。Independent Model & Workload ProfilesとGPU Parallel Scalingはトレース読み込みに対応していない。シミュレーションで生成したスケジュールは、実際のトレースの代わりにはならない。

## 結果を解釈する際の注意

- **シミュレーション結果はハードウェアベンチマークではない。** 実行時間、効率、メモリー要件、改善余地は、簡略化したモデルと設定条件から算出した値である。
- **プリセット値は初期設定のための仮定である。** 実機の仕様を自動検出した値、実測トラフィックの分布、または実行時の挙動を保証する値ではない。
- **異なるシミュレーターの結果をそのまま比較してはならない。** スケジューリングのロジック、入力条件、指標、モデル化の詳細度が異なる。方式間の比較は、同じシミュレーター内で条件をそろえて行う。
- **理想化した基準値は、実現可能な性能を保証しない。** 実際の実行は、カーネル、ランタイムのスケジューリング、メモリー割り当て、インターコネクトのトポロジー、同期、リソース競合など、完全には表現されていない要因にも左右される。
- **読み込んだトレースとシミュレーションイベントは、根拠の性質が異なる。** シミュレーションで生成されたIdle区間と、読み込んだトレースでイベントが記録されていない空白区間は同じものではない。

これらのツールは、インタラクティブな検討、仮説の形成、実行上のトレードオフの理解を目的としている。性能に関する結論は、対象となるモデル、ランタイム、GPUシステムでの実測によって検証する必要がある。
