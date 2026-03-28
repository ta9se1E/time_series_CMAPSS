This project uses the NASA Turbofan Engine Degradation Dataset (CMAPSS).

Dataset source:


Dataset characteristics:
https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data/resource/5224bcd1-ad61-490b-93b9-2817288accb8

Multiple engines
Time-series data (cycle-based)
~20 sensor measurements
Degradation behavior over time

Structure:

engine_id | cycle | sensor_1 | sensor_2 | ...

⚠️ Note:
The dataset is not included in this repository.
Please download it from the official source.

Project Goals

The objectives of this study are:

Understand industrial time-series data
Learn preprocessing techniques for sensor data
Build predictive maintenance models
Analyze relationships between sensors
Develop skills in industrial AI and process informatics
Analysis Plan
1. Data Exploration
Time-series visualization
Sensor trend analysis
Correlation analysis
2. Data Preprocessing
Missing value handling
Scaling
Time window creation
RUL calculation
3. Time-Series Models
LSTM
GRU
Temporal CNN

Goal: Predict remaining useful life (RUL)

4. Advanced Topics
Transformer models
Spatiotemporal modeling
Graph Neural Networks
Repository Structure
project/
│
├─ data/
├─ notebooks/
├─ src/
└─ README.md
Learning Focus
Industrial Machine Learning
Process Informatics
Multivariate Time-Series Analysis
Predictive Maintenance
Explainable AI
Future Work
Deep learning for time-series
Spatiotemporal modeling
Sensor network analysis
Real-world manufacturing data application
Author

This repository is part of my ongoing learning in:

Data Science
Industrial AI
Manufacturing analytics

====================================日本語===================================
航空機エンジン時系列データ分析プロジェクト

概要

このリポジトリでは、製造・設備データにおける時系列解析の学習と実験の記録をまとめています。
対象は、航空機エンジンの劣化データを模擬した公開データを用い、予知保全・異常検知・時系列モデリングの習得を目的としています。

本プロジェクトでは以下のスキル習得を目指しています。

製造・設備データの時系列解析
センサデータの前処理
劣化予測（Remaining Useful Life: RUL）
異常検知（Anomaly Detection）
製造業における機械学習の応用

このリポジトリは、学習ログおよび研究ノートとして継続的に更新していきます。

使用データセット

本プロジェクトでは、航空機エンジンの劣化シミュレーションデータである
NASA Turbofan Engine Degradation Dataset（CMAPSS） を使用します。

データ提供元：
NASA Open Data
https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data/resource/5224bcd1-ad61-490b-93b9-2817288accb8

データの特徴：

複数エンジンの時系列データ
センサ数：約20種類
時間ステップ（cycle）あり
劣化過程を含むデータ

データ構造：

engine_id | cycle | sensor_1 | sensor_2 | ... | sensor_n

このデータは、設備の状態が時間とともに劣化していく様子を表現した時系列データです。

※注意
データ本体はこのリポジトリには含めていません。
公式サイトからダウンロードしてください。

プロジェクトの目的

本プロジェクトでは以下を目的としています。

製造・設備の時系列データの理解
多変量時系列データの前処理手法の習得
劣化予測（RUL予測）のモデル構築
センサ間の関係性の分析
プロセスインフォマティクス・製造AIの基礎構築
分析計画

以下のステップで分析を進める予定です。

1. データ探索（EDA）
時系列プロット
センサごとの挙動分析
エンジンごとの劣化傾向確認
相関分析
2. データ前処理
欠損値処理
スケーリング
時系列ウィンドウ化
RUL（残寿命）の生成
3. 時系列モデル
LSTM
GRU
Temporal CNN

目的：
センサデータから設備の残寿命（RUL）を予測する

4. 高度解析（発展）
Transformerモデル
時空間モデル（Spatiotemporal Modeling）
グラフニューラルネットワーク（GNN）
リポジトリ構成
project/
│
├─ data/
│   └─ dataset_download.md
│
├─ notebooks/
│   ├─ 01_EDA.ipynb
│   ├─ 02_preprocessing.ipynb
│   └─ 03_modeling.ipynb
│
├─ src/
│   ├─ preprocessing.py
│   ├─ modeling.py
│   └─ evaluation.py
│
└─ README.md
学習テーマ

本プロジェクトでは以下の分野を重点的に学習します。

製造業データ分析（Manufacturing Data Science）
プロセスインフォマティクス
多変量時系列解析
設備の異常検知
予知保全（Predictive Maintenance）
今後の展開

将来的には以下のテーマにも取り組む予定です。

時系列深層学習（LSTM / Transformer）
時空間モデルによる設備解析
センサネットワーク解析（GNN）
実製造データへの応用
著者

本リポジトリは以下のテーマに関する学習・研究の一環として作成しています。

データサイエンス
製造AI
プロセスインフォマティクス