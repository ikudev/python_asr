# Jupyter Notebooks for *Pythonで学ぶ音声認識*

このディレクトリには、リポジトリ内の各章ディレクトリ（`00prepare` 〜 `07ctc_att_mtl`）をセクションごとの Jupyter Notebook に変換したファイルを格納しています。元のディレクトリ構成や `.py` ファイルは一切変更していません。

## 起動方法

リポジトリルートで仮想環境を有効化し、JupyterLab を起動してください。

```bash
source .venv/bin/activate
jupyter lab notebooks
```

カーネルには **Python (python_asr)** を選択してください。

## ノートブック一覧

| Notebook | 元ディレクトリ | 内容 |
| --- | --- | --- |
| [00prepare.ipynb](./00prepare.ipynb) | `00prepare` | JSUT コーパスのダウンロード・16kHz 変換・ラベル作成・データ分割（第3章） |
| [01compute_features.ipynb](./01compute_features.ipynb) | `01compute_features` | 波形/スペクトル/スペクトログラム可視化、FBANK・MFCC 抽出（第3章） |
| [02dp_matching.ipynb](./02dp_matching.ipynb) | `02dp_matching` | DP マッチング (DTW) による音声認識と可視化（第4章） |
| [03gmm_hmm.ipynb](./03gmm_hmm.ipynb) | `03gmm_hmm` | SGM-HMM / GMM-HMM の学習・認識・音素アライメント（第5章） |
| [04dnn_hmm.ipynb](./04dnn_hmm.ipynb) | `04dnn_hmm` | DNN-HMM の学習・認識・事後確率プロット（第6章） |
| [05ctc.ipynb](./05ctc.ipynb) | `05ctc` | CTC モデルの学習・デコード・エラー率評価（第7章） |
| [06rnn_attention.ipynb](./06rnn_attention.ipynb) | `06rnn_attention` | Attention Encoder-Decoder の学習・デコード・評価（第7章） |
| [07ctc_att_mtl.ipynb](./07ctc_att_mtl.ipynb) | `07ctc_att_mtl` | CTC + Attention マルチタスク学習・デコード・評価（第7章・付録） |

## ワークスペースの分離について

各ノートブック先頭のセットアップセルを実行すると、作業ディレクトリが `notebooks/workspace/<section>/` に設定されます。

- 生成される `data/`、`mfcc/`、`fbank/`、`exp/`、`*.png` などはすべて `notebooks/workspace/` 配下に保存され、元のセクションフォルダを汚しません。
- セクション間をまたぐ相対パス（例: `../data/...`, `../01compute_features/...`, `../03gmm_hmm/...`）は `notebooks/workspace/` 内でもそのまま解決されます。
- ヘルパーモジュール（`hmmfunc.py`, `my_model.py` 等）は `%%writefile` セルで `notebooks/workspace/<section>/` に書き出して編集・実験でき、スキップした場合は `sys.path` 経由で元ディレクトリのファイルがそのまま読み込まれます。

## 外部依存について

- **SoX CLI (`sox`)**: `00prepare.ipynb`、`02dp_matching.ipynb`、`03gmm_hmm.ipynb` でサンプリング周波数変換を実行するには、システムに `sox` が必要です（macOS の場合は `brew install sox`）。
- **PyTorch (`torch`)**: `04dnn_hmm.ipynb` 〜 `07ctc_att_mtl.ipynb` の学習・デコードには PyTorch が必要です（初期セットアップの `numpy`, `matplotlib`, `sox`, `pyyaml` には含まれていません）。

## 動作環境・互換性対応

以下の実行環境（`.venv`）に合わせて、変換後の `notebooks/*.ipynb` 内のコードに互換性アップデートを適用しています（元の `.py` ファイルやディレクトリは未変更です）。

- **動作確認済み環境**: Python `3.13.7` / `numpy 2.5.5` / `matplotlib 3.11.2` / `pyyaml 6.0.4` / `sox 1.5.0` / `jupyterlab 4.6.7` / `ipykernel 7.4.0`
- **NumPy 2.x 対応**: `01compute_features.ipynb`（`test_fft.py`、`test_pre_emphasis.py`、`test_cepstrum.py`）で削除済みの `np.int(...)` を `int(...)` に更新
- **欠落インポート修正**: `03gmm_hmm.ipynb`（`00_make_label.py`）に `import sys` を追加
- **PyTorch 2.x 対応**: `04dnn_hmm.ipynb` 〜 `07ctc_att_mtl.ipynb` の `torch.load(...)` に `map_location='cpu', weights_only=True` を追加
- **macOS / Python 3.13 / Jupyter `spawn` 対応**: `04dnn_hmm.ipynb` 〜 `07ctc_att_mtl.ipynb` の `DataLoader` で `num_workers=4` を `num_workers=0` に更新
- **Notebook 実行安全性・可視化**: `exit(...)` を `raise SystemExit(...)` に置換し、`savefig(...)` 後に `plt.show()` を追加
