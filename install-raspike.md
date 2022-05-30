## RasPike環境へのインストール

### RasPikeの実行環境の準備
[RasPikeのリポジトリ](https://github.com/ETrobocon/RasPike)で説明されている手順に従ってRasPikeの実行環境を準備します。
サンプルプログラムの動作確認まで行い、正しく接続・動作していることを確認してください。

### PyPyのインストール
通常のpython（CPython）よりも高速で動作するPyPyをインストールします。
PyPyには、いくつかのライブラリが使えないというデメリットがありますが、ループなどの標準的な動作がCPythonよりも高速になるというメリットがあります。
PyPyをRasPike環境にインストールするためには、Raspberry PIのターミナルから以下のコマンドを実行します。
```
sudo apt-get install pypy3
```

### etrobo_pythonのインストール
PyPyの実行環境に対してetrobo-pythonをインストールするため、ターミナルから以下のコマンドを実行します。
```
pypy3 -m pip install etrobo_python
```