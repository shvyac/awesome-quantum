# awesome-quantum（日本語）

[English README](README.md)

量子コンピューティングのリソース集。SDK、シミュレータ、誤り訂正、最適化・量子アニーリング、応用、HPC 連携、耐量子暗号、クラウドサービス、学習教材を、エンジニアリング(CAE/HPC)の視点も交えて整理。バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [SDK・プログラミングフレームワーク](#sdkプログラミングフレームワーク)
- [シミュレータとテンソルネットワーク](#シミュレータとテンソルネットワーク)
- [誤り訂正・エラー緩和・誤り耐性](#誤り訂正エラー緩和誤り耐性)
- [最適化と量子アニーリング](#最適化と量子アニーリング)
- [化学・材料・機械学習](#化学材料機械学習)
- [エンジニアリング・CAE・HPC と量子](#エンジニアリングcaehpc-と量子)
- [耐量子暗号](#耐量子暗号)
- [クラウド量子サービス](#クラウド量子サービス)
- [学習リソース](#学習リソース)
- [日本語の学習教材](#日本語の学習教材)
- [関連リスト](#関連リスト)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## SDK・プログラミングフレームワーク

量子回路を作成・変換し、シミュレータや実機で実行するための汎用ツールキット。

### Qiskit
IBM 主導のオープンソース SDK(Python/Rust/C)。回路・演算子・プリミティブを扱う、最も広く使われている量子 SDK。IBM Quantum の実機には qiskit-ibm-runtime 経由で接続。

- https://www.ibm.com/quantum/qiskit
- https://github.com/Qiskit/qiskit ![](https://shvyac.github.io/b/Qiskit/qiskit.svg)
- https://github.com/Qiskit/qiskit-ibm-runtime ![](https://shvyac.github.io/b/Qiskit/qiskit-ibm-runtime.svg)

### Cirq
Google Quantum AI による NISQ 回路向け Python フレームワーク。ゲート・モーメント・デバイス制約を細かく制御できる。

- https://quantumai.google/cirq
- https://github.com/quantumlib/Cirq ![](https://shvyac.github.io/b/quantumlib/Cirq.svg)

### PennyLane / Catalyst
Xanadu による微分可能な量子プログラミング基盤(量子機械学習・量子化学・最適化)。JAX/PyTorch と連携。Catalyst はハイブリッドプログラムを JIT コンパイル(MLIR/QIR)。

- https://pennylane.ai/
- https://github.com/PennyLaneAI/pennylane ![](https://shvyac.github.io/b/PennyLaneAI/pennylane.svg)
- https://github.com/PennyLaneAI/catalyst ![](https://shvyac.github.io/b/PennyLaneAI/catalyst.svg)

### CUDA-Q
NVIDIA の量子・古典ハイブリッド向け C++/Python プログラミングモデル。GPU シミュレータ・マルチ GPU クラスタ・多数の QPU バックエンドで実行。

- https://developer.nvidia.com/cuda-q
- https://github.com/NVIDIA/cuda-quantum ![](https://shvyac.github.io/b/NVIDIA/cuda-quantum.svg)

### Microsoft Quantum Development Kit (QDK)
Q# 言語・リソース見積もり・OpenQASM 対応・Quantum Katas チュートリアルを1つにまとめたリポジトリ(アーカイブ済みの microsoft/Quantum サンプルの後継)。

- https://learn.microsoft.com/azure/quantum/
- https://github.com/microsoft/qdk ![](https://shvyac.github.io/b/microsoft/qdk.svg)

### Amazon Braket SDK
Amazon Braket 用 Python SDK。複数ベンダーの QPU やマネージドシミュレータで回路・アナログハミルトニアンシミュレーションを実行。

- https://github.com/amazon-braket/amazon-braket-sdk-python ![](https://shvyac.github.io/b/amazon-braket/amazon-braket-sdk-python.svg)

### TKET
Quantinuum のハードウェア非依存な量子コンパイラ(C++ コア、Python API の pytket)。回路最適化パスと多数のバックエンドを提供。

- https://docs.quantinuum.com/tket/
- https://github.com/Quantinuum/tket ![](https://shvyac.github.io/b/Quantinuum/tket.svg)

### pyQuil / Yao.jl / Tequila / qBraid
Rigetti の Quil ベース Python ライブラリ(pyQuil)；Julia 製の拡張性の高い量子アルゴリズム設計フレームワーク(Yao.jl)；変分アルゴリズム向けの高水準抽象化(Tequila)；SDK 間のトランスパイルを行うプラットフォーム非依存ランタイム(qBraid)。

- https://github.com/rigetti/pyquil ![](https://shvyac.github.io/b/rigetti/pyquil.svg)
- https://github.com/QuantumBFS/Yao.jl ![](https://shvyac.github.io/b/QuantumBFS/Yao.jl.svg)
- https://github.com/tequilahub/tequila ![](https://shvyac.github.io/b/tequilahub/tequila.svg)
- https://github.com/qBraid/qBraid ![](https://shvyac.github.io/b/qBraid/qBraid.svg)

### Qrisp / Guppy / OpenQASM
型付き量子変数・自動アンコンピュテーション・ブロックエンコーディング/QSVT を備えた高水準 Python 量子アルゴリズムフレームワーク(Qrisp、Eclipse Foundation プロジェクト)；リアルタイム制御フローを持つ Quantinuum の Python ライクな量子・古典プログラミング言語、HUGR 経由でコンパイル(Guppy)；多くの SDK が採用する OpenQASM 3 の言語仕様とリファレンスパーサ(OpenQASM)。

- https://github.com/eclipse-qrisp/Qrisp ![](https://shvyac.github.io/b/eclipse-qrisp/Qrisp.svg)
- https://github.com/Quantinuum/guppylang ![](https://shvyac.github.io/b/Quantinuum/guppylang.svg)
- https://openqasm.com/
- https://github.com/openqasm/openqasm ![](https://shvyac.github.io/b/openqasm/openqasm.svg)

### MQT Core(Munich Quantum Toolkit)
ミュンヘン工科大学のオープンソース・ツールキットの中核。MLIR ベースのコンパイラ群、決定ダイアグラム、QIR 実行、HPC 連携向けの QDMI デバイスアクセスを備えた C++20/Python ライブラリ。

- https://github.com/munich-quantum-toolkit/core ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/munich-quantum-toolkit/core.svg)

---

## シミュレータとテンソルネットワーク

量子回路・多体系の古典シミュレーション。状態ベクトル・密度行列・スタビライザ・テンソルネットワーク法など(GPU/HPC 対応のものが多い)。

### Qiskit Aer
現実的なノイズモデル、GPU・MPI に対応した高性能回路シミュレータ。

- https://github.com/Qiskit/qiskit-aer ![](https://shvyac.github.io/b/Qiskit/qiskit-aer.svg)

### NVIDIA cuQuantum
状態ベクトル(cuStateVec)・テンソルネットワーク(cuTensorNet)・密度行列シミュレーション用 GPU ライブラリ。Qiskit Aer、Cirq/qsim、PennyLane、CUDA-Q のバックエンドとして利用。

- https://developer.nvidia.com/cuquantum-sdk
- https://github.com/NVIDIA/cuQuantum ![](https://shvyac.github.io/b/NVIDIA/cuQuantum.svg)

### Qulacs
日本発(大阪大学・QunaSys 由来)の高速な C++/Python 変分量子回路シミュレータ。

- https://github.com/qulacs/qulacs ![](https://shvyac.github.io/b/qulacs/qulacs.svg)

### qsim / QuEST
Cirq と統合された Google の最適化状態ベクトルシミュレータ(qsim)；オックスフォード発のマルチスレッド・分散・GPU 対応シミュレータ(QuEST)。

- https://github.com/quantumlib/qsim ![](https://shvyac.github.io/b/quantumlib/qsim.svg)
- https://github.com/QuEST-Kit/QuEST ![](https://shvyac.github.io/b/QuEST-Kit/QuEST.svg)

### QuTiP
Python 用量子ツールボックス。開放量子系・マスター方程式・量子光学・パルスレベルのダイナミクス。

- https://qutip.org/
- https://github.com/qutip/qutip ![](https://shvyac.github.io/b/qutip/qutip.svg)

### quimb / ITensors.jl
量子情報・回路シミュレーション・多体物理(DMRG、MPS、PEPS)向けテンソルネットワークライブラリ。Python(quimb)と Julia(ITensors.jl)。

- https://github.com/jcmgray/quimb ![](https://shvyac.github.io/b/jcmgray/quimb.svg)
- https://github.com/ITensor/ITensors.jl ![](https://shvyac.github.io/b/ITensor/ITensors.jl.svg)

### PPVM(QuEra)
量子プロセッサのデジタルツインを構築する Rust/Python の回路シミュレーション基盤。ハードウェアノイズ、原子の損失、古典デコードまで扱い、GPU 高速化は NVIDIA と共同開発。

- https://github.com/QuEraComputing/ppvm ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/QuEraComputing/ppvm.svg)

---

## 誤り訂正・エラー緩和・誤り耐性

量子誤り訂正(QEC)研究、現在のノイズのある実機でのエラー緩和、誤り耐性アルゴリズムのリソース見積もりのためのツール。

### Stim / PyMatching
QEC 実験向けの非常に高速なスタビライザ回路シミュレータ・サンプラ(Stim)；表面符号などの QEC 符号用の最小重み完全マッチングデコーダ(PyMatching)。

- https://github.com/quantumlib/Stim ![](https://shvyac.github.io/b/quantumlib/Stim.svg)
- https://github.com/oscarhiggott/PyMatching ![](https://shvyac.github.io/b/oscarhiggott/PyMatching.svg)

### Mitiq
Unitary Foundation によるエラー緩和ツールキット(ゼロノイズ外挿、確率的エラー打ち消しなど)。主要な量子 SDK・実機に対応。

- https://mitiq.readthedocs.io/
- https://github.com/unitaryfoundation/mitiq ![](https://shvyac.github.io/b/unitaryfoundation/mitiq.svg)

### Qualtran
誤り耐性量子アルゴリズムを記述・解析する Google のライブラリ。量子ビット数・T ゲート数などのリソース見積もりを含む。

- https://github.com/quantumlib/Qualtran ![](https://shvyac.github.io/b/quantumlib/Qualtran.svg)

### CUDA-Q QEC / Tesseract decoder
量子符号の構築・シミュレーションと CPU/GPU デコードを行う NVIDIA の Python/C++ ライブラリ(CUDA-Q QEC)；表面符号・カラー符号などに対応する Google Quantum AI の探索型(A*)デコーダ、C++/Python 実装(Tesseract)。

- https://github.com/NVIDIA/cudaq-qec ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/NVIDIA/cudaq-qec.svg)
- https://github.com/quantumlib/tesseract-decoder ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/quantumlib/tesseract-decoder.svg)

---

## 最適化と量子アニーリング

組合せ最適化(スケジューリング、配送経路、設計最適化)向けの QUBO / イジング定式化、量子アニーラ、量子インスパイアドソルバ。

### D-Wave Ocean SDK
問題の定式化(BQM/CQM、dimod)と、D-Wave の量子アニーラ・ハイブリッドソルバ・古典サンプラでの求解を行う Python ツール群。9.5(2026年9月)からは、ゲート型回路を Python 埋め込み言語 QCDL で記述し Leap 上のデュアルレール・シミュレータで実行する dwave-gate も同梱。

- https://docs.dwavequantum.com/
- https://github.com/dwavesystems/dwave-ocean-sdk ![](https://shvyac.github.io/b/dwavesystems/dwave-ocean-sdk.svg)

### OpenJij / PyQUBO
日本発のオープンソース Ising/QUBO フレームワーク。シミュレーテッドアニーリング・シミュレーテッド量子アニーリングを搭載(OpenJij、Jij 社)；数式から QUBO を構築する DSL(PyQUBO、リクルート)。

- https://github.com/Jij-Inc/OpenJij ![](https://shvyac.github.io/b/Jij-Inc/OpenJij.svg)
- https://github.com/recruit-communications/pyqubo ![](https://shvyac.github.io/b/recruit-communications/pyqubo.svg)

### Simulated Bifurcation
シミュレーテッド分岐アルゴリズム(東芝が提案した量子インスパイアドな Ising/QUBO ソルバ)の CPU/GPU(PyTorch)実装。

- https://github.com/bqth29/simulated-bifurcation-algorithm ![](https://shvyac.github.io/b/bqth29/simulated-bifurcation-algorithm.svg)

---

## 化学・材料・機械学習

電子状態計算、量子機械学習、サンプリングベース手法のためのアプリケーションライブラリ。

### OpenFermion / Qiskit Nature
電子状態・フェルミオン系の量子アルゴリズムをコンパイル・解析(OpenFermion)；化学・物理など自然科学の問題向け Qiskit フレームワーク(Qiskit Nature)。

- https://github.com/quantumlib/OpenFermion ![](https://shvyac.github.io/b/quantumlib/OpenFermion.svg)
- https://github.com/qiskit-community/qiskit-nature ![](https://shvyac.github.io/b/qiskit-community/qiskit-nature.svg)

### Qiskit SQD
サンプリングベース量子対角化(SQD)。ノイズのある量子サンプルを古典計算(しばしば HPC)で後処理し、化学問題の固有値を推定。リポジトリ名は qiskit-addon-sqd から qiskit-sqd に変更。

- https://github.com/Qiskit/qiskit-sqd ![](https://shvyac.github.io/b/Qiskit/qiskit-sqd.svg)

### Qiskit Machine Learning
量子カーネル・量子ニューラルネットワーク・PyTorch 連携による量子機械学習ライブラリ。現在は英国 UKRI-STFC ハートリーセンターが保守(リポジトリは stfc/qiskit-machine-learning に移転)。

- https://github.com/stfc/qiskit-machine-learning ![](https://shvyac.github.io/b/stfc/qiskit-machine-learning.svg)

### OpenQARP(富士通)
Open Quantum Application Research Package。状態準備・ユニタリ合成・位相推定などを再利用可能なブロックとして組み合わせる、量子化学・量子シミュレーション研究向けフレームワーク。2026年9月に富士通がオープンソース化し、アプリケーションのコード量を約7割削減できるとしている。

- https://github.com/OpenQARP/openqarp ![](https://shvyac.github.io/b/OpenQARP/openqarp.svg)

---

## エンジニアリング・CAE・HPC と量子

量子プロセッサと HPC センターの統合、および工学シミュレーション(CFD・偏微分方程式)向け量子アルゴリズムの研究。

### QRMI / Slurm SPANK plugins
オンプレミス/クラウドの QPU を扱うベンダー非依存の量子リソース管理インタフェース(QRMI、Rust/Python/C)と、HPC ジョブの一部として量子リソースをスケジュールする Slurm プラグイン。

- https://github.com/qiskit-community/qrmi ![](https://shvyac.github.io/b/qiskit-community/qrmi.svg)
- https://github.com/qiskit-community/spank-plugins ![](https://shvyac.github.io/b/qiskit-community/spank-plugins.svg)

### OQTOPUS
クラウド量子コンピュータを運用するためのオープンソースのソフトウェア基盤(Open Quantum Toolchain for OPerators & USers)。日本(大阪大学ほか)で開発。

- https://github.com/oqtopus-team/oqtopus-cloud ![](https://shvyac.github.io/b/oqtopus-team/oqtopus-cloud.svg)

### Quantum CFD research
EU Horizon の QCFD プロジェクト(数値流体力学向け量子アルゴリズム)と、ハンブルク工科大学(TUHH)の量子 CFD 研究ページ。

- https://cordis.europa.eu/project/id/101080085 — EU CORDIS:QCFD プロジェクト
- https://www.tuhh.de/fds/research/current/qcfd — TUHH の QCFD

---

## 耐量子暗号

量子計算機を持つ攻撃者に備えた古典システムの暗号移行。

### liboqs (Open Quantum Safe)
耐量子の鍵カプセル化・署名アルゴリズム(NIST 標準の ML-KEM / ML-DSA を含む)の C ライブラリ。試作や TLS/SSH への組み込みに。

- https://openquantumsafe.org/
- https://github.com/open-quantum-safe/liboqs ![](https://shvyac.github.io/b/open-quantum-safe/liboqs.svg)

### NIST PQC
NIST の耐量子暗号標準化プロジェクト(FIPS 203/204/205)。

- https://csrc.nist.gov/projects/post-quantum-cryptography

---

## クラウド量子サービス

実機の量子コンピュータを利用できるマネージドサービス。

### Cloud platforms
QPU でジョブを実行するための主要なクラウド窓口。

- https://quantum.cloud.ibm.com/ — IBM Quantum Platform
- https://aws.amazon.com/braket/ — Amazon Braket(複数ベンダーの QPU)
- https://azure.microsoft.com/solutions/quantum-computing — Azure Quantum
- https://quantumai.google/ — Google Quantum AI
- https://www.dwavequantum.com/solutions-and-products/cloud-platform/ — D-Wave Leap(アニーリング・ハイブリッドソルバ)

---

## 学習リソース

講座・教科書・対話型チュートリアル。

### Courses & tutorials
無料の公式学習コンテンツ。

- https://quantum.cloud.ibm.com/learning — IBM Quantum Learning(Qiskit 講座)
- https://pennylane.ai/codebook — PennyLane Codebook
- https://github.com/microsoft/qdk/tree/main/katas — Microsoft Quantum Katas(QDK リポジトリ内)
- https://quantum.country/ — Quantum Country(Matuschak と Nielsen による記憶定着型エッセイ)
- https://qosf.org/ — Quantum Open Source Foundation(メンタリング、プロジェクト一覧)

---

## 日本語の学習教材

日本の大学・高専の学生向けの、日本語で読める無料の量子教材。

### 量子技術高等教育拠点(Quantum Academy)
国立情報学研究所(NII)が東京大学・名古屋大学・九州大学・慶應義塾大学と運営する教育拠点。オンライン講義、オープンな教材データベース(CC BY-SA)、標準カリキュラムを提供(Q-LEAP 人材育成プログラム)。学部〜大学院レベル。

- https://qacademy.jp/
- https://www.nii.ac.jp/news/upload/nii_newsrelease_20230612.pdf — 教材データベース公開に関する NII プレスリリース

### 東京大学 量子技術教育プログラム(QEd)
量子ハードウェアごとの講義動画と資料:光量子計算・光量子通信、イオントラップ、光原子時計、冷却原子量子シミュレーション、浮揚電子、核磁気共鳴(NMR)。

- https://ch.u-tokyo.ac.jp/series/?id=DAPjNC3oaALB — UTokyo Channel
- https://ocw.u-tokyo.ac.jp/lecture_files/11447/1/notes/ja/QEd_introduction.pdf — イントロダクション資料

### Quantum Native Dojo
QunaSys による無料の自習教材。量子コンピュータの基礎から NISQ アルゴリズム、誤り訂正までを Google Colab で動く Jupyter ノートブックで学べる(学部レベルの数学が前提)。講談社から書籍版も刊行。

- https://dojo.qulacs.org/ja/latest/
- https://github.com/qulacs/quantum-native-dojo ![](https://shvyac.github.io/b/qulacs/quantum-native-dojo.svg)

### Quantum Tokyo
日本の Qiskit コミュニティ。IBM Quantum Learning の講座(「量子情報の基礎」など)の日本語訳、Qiskit 入門、Qiskit Global Summer School の資料をまとめている。

- https://quantum-tokyo.github.io/introduction/intro.html
- https://github.com/quantum-tokyo/introduction ![](https://shvyac.github.io/b/quantum-tokyo/introduction.svg)

### アニーリング・最適化のチュートリアル
イジング模型、QUBO/HUBO、組合せ最適化、量子アニーリングの日本語チュートリアル。

- https://tutorial.openjij.org/ja/intro.html — OpenJij Book(Jij)
- https://amplify.fixstars.com/ja/demo — Fixstars Amplify オンラインデモ&チュートリアル(無料登録が必要)

### 量子力学の基礎
日本語で学べる物理の基礎。

- https://eman-physics.net/quantum/contents.html — EMANの量子力学(学部物理レベル、個人サイト)
- https://ocw.kyoto-u.ac.jp/ — 京都大学 OCW(講義動画・資料、CC BY-NC-SA)

---

## 関連リスト

- https://github.com/desireevl/awesome-quantum-computing ![](https://shvyac.github.io/b/desireevl/awesome-quantum-computing.svg) — 量子コンピューティングの学習・開発リソース
- https://github.com/qosf/awesome-quantum-software ![](https://shvyac.github.io/b/qosf/awesome-quantum-software.svg) — オープンソース量子ソフトウェア
- https://github.com/krishnakumarsekar/awesome-quantum-machine-learning ![](https://shvyac.github.io/b/krishnakumarsekar/awesome-quantum-machine-learning.svg) — 量子機械学習の基礎・アルゴリズム・教材
- https://github.com/artix41/awesome-quantum-ml ![](https://shvyac.github.io/b/artix41/awesome-quantum-ml.svg) — 量子機械学習の論文
- https://github.com/veorq/awesome-post-quantum ![](https://shvyac.github.io/b/veorq/awesome-post-quantum.svg) — 耐量子暗号
- https://github.com/francois-marie/awesome-quantum-computing-experiments ![](https://shvyac.github.io/b/francois-marie/awesome-quantum-computing-experiments.svg) — 主要な量子実験のデータベース(誤り訂正中心)
- https://github.com/poig/Qc_book_list ![](https://shvyac.github.io/b/poig/Qc_book_list.svg) — 量子コンピューティング独学用の書籍リスト
- https://github.com/shvyac/awesome-hpc ![](https://shvyac.github.io/b/shvyac/awesome-hpc.svg) — HPC ツール(スケジューラ、MPI、GPU)
- https://github.com/shvyac/awesome-open-source-solvers ![](https://shvyac.github.io/b/shvyac/awesome-open-source-solvers.svg) — オープンソースの FEM/CFD/科学技術ソルバ
- https://awesome.re/ — Awesome マニフェスト

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
