# ロックステップコア技術まとめ
**NVIDIA Orin / Renesas R-Car V4H — ISO 26262 機能安全 · Cortex-R52 · TCM · WCET**

---

## 1. ロックステップコアとは

ロックステップ（Dual Core Lock-Step / DCLS）とは、2つのコアが全く同じ命令を同一クロックで実行し、出力をサイクルごとにコンパレータで照合する方式です。不一致が検出された瞬間にエラーとして扱います。

> **目的：** ランダムハードウェア故障（Random Hardware Fault）をサイクル単位で検出し、ISO 26262 ASIL D に必要な Diagnostic Coverage（DC）を達成する。

外部からは「1つのコア」として見えつつ、内部では2コアが冗長動作しています。処理スループットは半減しますが、フォールトの検出確率は大幅に向上します。

---

## 2. メインCPUとロックステップコアの性能的な違い

### 2-1. アーキテクチャ比較

| 観点 | メインCPU（通常コア） | ロックステップコア（DCLS） |
|------|----------------------|---------------------------|
| 実行方式 | Out-of-order（投機実行あり） | In-order（確定的実行） |
| コア数効率 | Nコアで Nスレッドを並列処理 | 2コアで1スレッドを実行（実効コア数は半減） |
| スループット | 高い（コア数フル活用） | 低い（同じダイ面積で仕事量が半分） |
| レイテンシ | 平均は速いが最悪ケースは不確定 | 平均は遅いが最悪ケースが予測可能 |
| 消費電力 | 低い（1コアで1処理） | 高い（2コアで1処理 → 約2倍の動的電力） |
| WCET解析 | 困難（投機実行・OoOEの影響大） | 容易（確定的パイプライン） |
| キャッシュ | 大容量L1/L2/L3、コヒーレンシあり | 小容量L1 + TCM中心、コヒーレンシなし（FSI） |
| 主な用途 | ADAS演算・AI推論・OS実行 | 安全監視・フェイルセーフ制御・WDT |

### 2-2. NVIDIA Orin の構成

Orin には2種類のロックステップ構成があります。

| 項目 | メインCPU（Cortex-A78AE） | FSI（Cortex-R52 DCLS） |
|------|--------------------------|------------------------|
| コア数 | 12コア（Split Mode使用時） | 4基のDCLS R52 |
| 動作周波数 | 2.2 GHz | ～600 MHz |
| 性能 | SPEC CPU2017: 39.36（12コア推定） | ～10K ASIL D DMIPS |
| TCM | なし（L1/L2/L3キャッシュ） | 各512KB（ATCM 256 + BTCM 128 + CTCM 128） |
| 電源・クロック | メインSoCと共有 | 独立電源レール・独立XTAL |
| 通信ペリフェラル | 豊富（PCIe、USB、Ethernet等） | CAN×2、SPI×1 |
| ASIL | ASIL-B チップ（SoC全体） | ASIL-D（FSI単体） |
| OSサポート | Linux / QNX 等 | ベアメタル or SafeRTOS |

**補足：Cortex-A78AE の Split / Lock-Step 切り替え**

A78AE はハードウェアレベルで Split Mode（12コアフル活用）と Lock-Step Mode（6コアとして使用）を切り替え可能。Jetson AGX Orin では device tree の `num_clusters_1core_pair_lockstep` 等で設定します。

### 2-3. Renesas R-Car V4H の構成

| 項目 | メインCPU（Cortex-A76） | 安全コア（Cortex-R52 DCLS） |
|------|------------------------|----------------------------|
| コア数 | 4コア | 3クラスタ（各クラスタがDCLS） |
| 動作周波数 | 1.8 GHz | 1.4 GHz |
| 性能 | 49K DMIPS | 最大25K DMIPS（新世代） |
| ASIL | ASIL-B | ASIL-D |
| 外部MCU代替 | 不可 | 可能（CAN/FlexRay処理を統合） |
| OS | Linux / Hypervisor | ベアメタル or RTOS |

V4H の特徴は R52 DCLS コアを SoC 内蔵することで外付けMCUを省略できる点です。これにより BOM コスト削減と基板面積の縮小が可能になります。

---

## 3. TCM（Tightly Coupled Memory）とは

### 3-1. 概要

TCM（Tightly Coupled Memory）はプロセッサコアに直結した専用のSRAMメモリ領域です。キャッシュとは異なり、アドレス空間に固定マッピングされていて、アクセスすれば必ず **0ウェイトサイクル（1クロック）** で返ってくることが保証されています。

```
通常のメモリアクセス（キャッシュあり）:
  コア → L1キャッシュ → [ヒット: 数サイクル]
                      → [ミス: L2 → DRAM → 数十〜数百サイクル]
                         ↑ここが確率的で予測不能

TCMアクセス:
  コア → TCM → 常に1サイクル（保証）
               ↑ミスが構造的に存在しない
```

### 3-2. キャッシュとの決定的な違い

| 観点 | キャッシュ | TCM |
|------|----------|-----|
| アクセス時間 | ヒット: 数サイクル / ミス: 数十〜数百サイクル | 常に1サイクル（保証） |
| 確定性 | 確率的（ミスの有無に依存） | 完全に決定的 |
| WCET解析 | 困難（ミスペナルティを考慮が必要） | 容易（固定レイテンシ） |
| 管理方法 | ハードウェアが自動制御 | ソフトウェアがアドレスで明示的に制御 |
| 容量 | 比較的大きい（L1: 32-64KB, L2: 256KB-1MB） | 小さい（数百KB程度） |
| 用途 | 汎用データ・コードの高速化 | 安全クリティカルなコード・データ専用 |

### 3-3. Cortex-R52 の TCM 構成

| TCM種別 | 用途 | Orin FSI | バス接続 |
|---------|------|----------|---------|
| ATCM（A-TCM） | 主にコード（命令） | 256 KB | 命令フェッチバスに直結 |
| BTCM（B-TCM） | データ・スタック | 128 KB | データバスに直結 |
| CTCM（C-TCM） | 追加データ領域 | 128 KB | データバスに直結 |

ATCM は命令フェッチバスに、BTCM/CTCM はデータバスにそれぞれ直結しているため、コードとデータに同時アクセスでき、パイプラインストールを最小化します。

### 3-4. なぜ安全系で必須なのか

ISO 26262 や AUTOSAR で要求される WCET（Worst Case Execution Time）の解析において、キャッシュが絡むと最悪ケースの計算が非常に困難になります。TCM はアクセス時間が完全に固定なので、タイミング解析がシンプルになり、「最悪でも○ms以内に完了する」という保証が得られます。

---

## 4. ロックステップコアで実効速度を上げるための実装指針

> **基本思想：** 通常コアの「平均速度を上げる」とは目標が異なる。ロックステップコアでは **「最悪ケースを短く・確定的にする」** ことが目標。

### 4-1. 最重要：TCM への配置

ロックステップコアの性能最適化で最も効果が高いのは TCM の適切な活用です。

- クリティカルパスのコード → **ATCM** に配置（リンカスクリプトで `.itcm` セクションを指定）
- 状態変数・リングバッファ・スタック → **BTCM/DTCM** に配置
- 割り込みベクタテーブル → ATCM の先頭に配置（割り込みエントリのレイテンシを固定化）
- ラージデータは TCM に収まるよう小さく設計（構造体のパディング削減、事前計算の活用）

```c
// リンカスクリプトでの TCM 配置例
__attribute__((section(".itcm"))) void safety_handler(void) { ... }
__attribute__((section(".dtcm"))) static uint32_t ctrl_state[N];
```

### 4-2. FPU の明示的な有効化

コンパイラオプションを正しく指定しないとソフトウェアエミュレーションにフォールバックし、浮動小数点演算が 10〜100 倍遅くなります。

- `-mfpu=fpv5-d16 -mfloat-abi=hard` を必ず指定
- 割り込みハンドラ内での浮動小数点使用は FPU コンテキスト保存コストが増えるため注意

### 4-3. 分岐・ループの最適化

- クリティカルパスの条件分岐を減らし、条件付き move（`CSEL` 等）を活用
- 小さなループは `#pragma GCC unroll` でアンロール
- 配列処理は NEON（SIMD）インスト利用か auto-vectorization を活用

```c
// 条件分岐を減らす例
int result = (x > 0) ? a : b;  // コンパイラが CSEL を生成しやすい

// ループアンロール
#pragma GCC unroll 4
for (int i = 0; i < N; i++) { ... }
```

### 4-4. メモリバリアの適切な挿入

ロックステップコアは In-order 実行ですが、コンパイラの最適化やバス順序の問題は依然として存在します。

- 共有メモリへのアクセスには `DMB` / `DSB` を適切に挿入
- レジスタ・ハードウェアペリフェラルへのアクセスには `volatile` を正しく使用
- **Orin FSI 固有：** コア間共有 SRAM アクセス後は明示的なキャッシュフラッシュ/インバリデートが必要（コヒーレンシなし）

### 4-5. スケジューラビリティ解析

- タスク数増加による TCM 容量の枯渇に注意（設計初期に上限を決める）
- 優先度逆転を防ぐため Priority Inheritance プロトコルまたはロックフリー設計
- RTA（Response Time Analysis）で WCRT（最悪応答時間）を事前に保証

### 4-6. Orin FSI 固有の注意事項

- メインCPU（A78AE）との直接メモリ共有は不可。SafetyServices API 経由で通信
- 通信レイテンシを含めた WCET バジェットを計算すること
- FSI は MB2 段階でロードされるため、初期化コードの重さを考慮

### 4-7. V4H 固有の注意事項

- 外部MCU代替として CAN/FlexRay 処理を R52 に集約する場合、通信割り込みの WCRT を事前に確認
- A76 クラスタとのデータ共有ではメモリバリア命令の挿入箇所を明確に管理

### 4-8. 優先度チェックリスト

| 優先度 | 対策 | 期待効果 |
|--------|------|---------|
| **最高** | クリティカルパスのコード・データを TCM に配置 | WCET が劇的に改善（外部DRAM比で10〜100x） |
| **高** | 割り込みベクタとスタックを TCM に配置 | 割り込みレイテンシの固定化 |
| **高** | FPU を明示的に有効化 | 浮動小数点の10〜100x高速化 |
| **中** | WCET 解析ツールでキャッシュ影響を可視化 | 設計保証の取得 |
| **中** | メモリバリアの適切な挿入 | データ整合性の保証 |
| **中** | スケジューラビリティ解析（RTA） | WCRT の保証 |

---

## 5. 参考リンク

### ARM 公式ドキュメント

- [**Cortex-R52 Technical Reference Manual**](https://developer.arm.com/documentation/100026/latest/)  
  TCM の詳細仕様、パイプライン動作、DCLS 設定

- [**Cortex-R52/R52+ Programmer's Guide**](https://documentation-service.arm.com/static/684168dd0e569e6ff14edad1)  
  TCM の有効化手順、キャッシュ管理、ブート

- [**Cortex-R52 Product Brief**](https://www.arm.com/-/media/global/products/processors/cortex-r/arm_cortex-r52_datasheet.pdf)  
  ECC 付き TCM/キャッシュ、DCLS（Split-Lock）モードの概要

### NVIDIA Orin 関連

- [**NVIDIA DriveOS FSI 開発者ガイド (v7.0.3)**](https://developer.nvidia.com/docs/drive/drive-os/7.0.3/public/drive-os-linux-sdk/embedded-software-components/Functional_Safety_Island_FSI/Functional_Safety_Island.html)  
  FSI の構成（DCLS R52、TCM、SRAM、CAN、SPI）と API

- [**NVIDIA Orin SoC — Hot Chips 34 発表資料 (2022)**](https://hc34.hotchips.org/assets/program/conference/day2/ADAS%20and%20Grace/HC2022.NVIDIA.Mike_Ditty.v6.pdf)  
  Safety Island の詳細仕様と性能数値

- [**Cortex-A78AE Split/Lock-Step 設定（NVIDIA Developer Forum）**](https://forums.developer.nvidia.com/t/enable-dual-core-lock-step-for-arm-cpu-on-orin-chips/221371)  
  メインCPU のロックステップ切り替え設定方法

### Renesas R-Car V4H 関連

- [**R-Car V4H 製品ページ**](https://www.renesas.com/en/products/r-car-v4h)  
  Cortex-R52 DCLS コアの仕様（25K DMIPS, 1.4GHz, ASIL-D）

- [**Renesas R-Car V4H プレスリリース (2022)**](https://www.renesas.com/en/about/newsroom/renesas-unveils-r-car-v4h-automated-driving-level-2-level-3-support-high-volume-vehicle-production)  
  A76 vs R52 DCLS の役割分担、外部MCU不要化の説明

### 実装参考資料

- [**Cortex-R52 ATCM/BTCM/CTCM 有効化コード例**](https://titron.github.io/2024/01/30/Cortex-R52_enable_ATCM_BTCM_CTCM/)  
  TCM 有効化の具体的なアセンブリ・C コード（リンカスクリプト含む）

- [**ARM Cortex-R52 実装・ソフトウェア設計コース概要**](https://www.ac6-formation.com/en/cours.php/cat_ARM/ref_RR3/arm-cortex-r52-r52-implementation-and-software-design)  
  TCM・キャッシュ・MPU・DCLS・パイプラインタイミングの体系的学習ガイド

---

*本資料はClaude（Anthropic）との会話内容をまとめたものです。公式仕様については各リンク先の一次資料を参照してください。*
