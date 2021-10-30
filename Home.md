# 目次
- [URL・API設計](https://github.com/jphacks/C_2118/wiki/URL%E3%83%BBAPI%E8%A8%AD%E8%A8%88)

# 環境構築
Python 3.10をインストールする。

- https://www.python.org/downloads/


このリポジトリをCloneする。
```
$ git clone git@github.com:jphacks/C_2118.git
```

## 掲示板本体
ディレクトリに移動する。
```
$ cd C_2118/web
```

venv(標準ライブラリ)で仮想環境を作成する。
```
$ python -m venv myenv
```

作成した仮想環境をアクティベートする。
- Mac, Linux
```
$ source myenv/bin/activate
```

- Windows
```
> .\myenv\Scripts\activate
```

必要なライブラリをインストールする。
```
$ pip install -r requirements.txt
```

(`data.sqlite`が無い場合)データベースを初期化する。
```
$ flask init-db
```

`.env`ファイルを作成し以下をコピペしてAPIのキーなどを記述する。
```
# gooラボAPIのアプリケーションID 
GOO_LAB_APP_ID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

## 感情分析APIサーバー

以下の操作はすべて、 `/api/sentiment/` 内で行ってください。

venv作るところまでは一緒。

[https://github.com/BandaiNamcoResearchInc/sentiment-analysis-adapter/releases](https://github.com/BandaiNamcoResearchInc/sentiment-analysis-adapter/releases) にあるadapterを展開して、`./adapter/sst-2/` となるようにする。

transformersとやらをcloneする。
```
$ git clone https://github.com/huggingface/transformers
```

必要なライブラリをインストールする。
```
$ pip install -r requirements.txt
```

# 実行
以下のコマンドを実行し`http://127.0.0.1:5000/`を開く。
```
$ python app.py
```

# 開発
**masterに直接Pushは厳禁！**

ローカル環境でブランチを切る。ブランチ名は被らないかつ具体的な名前を適当につける。(developなどはNG)

ローカル環境で作業が終わったらCommitしてPushする。

[Pull Request](https://github.com/jphacks/C_2118/pulls)を出してmasterへのMergeを依頼する。

プルリクを出した人とは別の人が確認をして問題がなければmasterに取り込まれる。不要なブランチは各自で消す。
