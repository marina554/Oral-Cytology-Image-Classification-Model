Oral Cytology Image Classification Model
Overview

This project builds a deep learning model to classify oral cytology slide images into four classes — Normal (NILM), Low-grade dysplasia, High-grade dysplasia, and SCC (Squamous Cell Carcinoma) — using the OOPID dataset. Starting from a small dataset (about 80 images), the project implements transfer learning, data augmentation, and classification evaluation.

Motivation

Leverage my practical experience as a cytotechnologist in AI

Demonstrate “clinical knowledge + technical skill” in the field of Medical-AI

Examine feasibility of effective classification from small data

Dataset

Dataset used: OOPID (Open Oral Pathology Images Dataset)

Classes: NILM, low-grade, high-grade, SCC

Total images: ≈ 80 (train + test)

Tech Stack

Python 3.x / PyTorch

torchvision (Data augmentation, ImageFolder, etc.)

Transfer learning: ResNet-18 (pretrained on ImageNet)

Others: NumPy, scikit-learn (confusion matrix), matplotlib

Model Architecture & Training

Data augmentation (horizontal & vertical flip, rotation, color jitter) applied

Batch size: 8

Epochs: 20

Output classes: 4

Experimental Results

Evaluation with Confusion Matrix on test set:

True label ↓ / Predicted label →	NILM	low-grade	high-grade	SCC
NILM	8	0	0	0
low-grade	0	3	1	0
high-grade	0	0	8	0
SCC	0	0	1	3

Especially high-grade detection shows high accuracy. Given the small dataset, these results are promising.

Future Improvements & Outlook

Add interpretability via Grad-CAM to visualize what the model looks at

Compare performance with other architectures (e.g., EfficientNet)

Expand dataset or incorporate external data for better generalization

Build a Web demo (Streamlit / Gradio) for easier demonstration

Usage Example (Quick Start)
# install dependencies
pip install torch torchvision matplotlib scikit-learn

# example inference
python predict.py --image path/to/image.jpg

License & Data Use

Dataset: OOPID (copyright retained, allowed for non-commercial, research/educational use)

Code: MIT License (to be included in this repository)

---------------------------Japanese-------------------------------------------

# 口腔細胞診画像分類モデル (Oral Cytology Classification Model)

## 概要
本プロジェクトは、口腔細胞診スライド画像（OOPID データセット）を使い、正常〜異形成〜悪性 (SCC) までの 4 クラスを分類するディープラーニングモデルを構築したものです。  
少量データ (約 80 枚) から始め、転移学習、データ拡張 (augmentation)、および分類評価までを一貫して実装しました。

## モチベーション
- 細胞検査士としての実務経験を AI に活かす  
- 医療 × AI の分野で “現場知識 + 技術力” を示す  
- 少データでも実用的な分類性能を示すことの可能性検証  

## データセット
- 使用データセット: OOPID (Open Oral Pathology Images Dataset)  
- クラス構成: `NILM`, `low-grade`, `high-grade`, `SCC`  
- 合計枚数: 約 80 枚 (train + test)  

## 技術スタック
- Python 3.x / PyTorch  
- torchvision (データ拡張, ImageFolder など)  
- 転移学習: ResNet-18 (ImageNet pretrained)  
- その他: NumPy, scikit-learn (混同行列など), matplotlib  

## モデル構成と学習
- データ拡張 (水平・垂直反転, 回転, 色調変更) を導入  
- バッチサイズ: 8  
- 学習エポック数: 20  
- 出力クラス数: 4  

## 実験結果
- 混同行列による評価 (test データ)  
  | 真のラベル ↓ / 予測ラベル → | NILM | low-grade | high-grade | SCC |
  |------------------------------|------|-----------|------------|------|
  | NILM                        | 8    | 0         | 0          | 0    |
  | low-grade                   | 0    | 3         | 1          | 0    |
  | high-grade                  | 0    | 0         | 8          | 0    |
  | SCC                         | 0    | 0         | 1          | 3    |

- 特に high-grade の分類精度が高く、少量データながら有望な結果を示す  

## 今後の改善・展望
- Grad-CAM／可視化によるモデルの注目領域の提示  
- モデル比較 (EfficientNet など) による性能向上  
- データセット拡張や外部データ導入による汎化性能の検証  
- Web アプリ化 (Streamlit / Gradio) によるデモの公開  

## 使用方法 (簡易)
```bash
# 必要ライブラリのインストール
pip install torch torchvision matplotlib scikit-learn

# モデルのロード & 推論例
python predict.py --image path/to/image.jpg
ライセンス等
使用データセット: OOPID (著作権保持、非営利／研究目的で利用可)

コード: MIT ライセンス (このリポジトリに明記予定)
