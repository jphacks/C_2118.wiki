Welcome to the C_2118 wiki!

# 環境構築
Python 3.10をインストールする。

- https://www.python.org/downloads/


このリポジトリをCloneしてディレクトリに移動する。
```
$ git clone git@github.com:jphacks/C_2118.git
$ cd C_2118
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

# 実行
以下のコマンドを実行し`http://127.0.0.1:5000/`を開く。
```
$ python app.py
```
