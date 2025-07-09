## RasPike-ART環境の構築

### RasPike-ARTの実行環境の準備
[RasPike-ARTのリポジトリ](https://github.com/ETrobocon/RasPike-ART)で説明されている手順に従ってRasPike-ARTの実行環境を準備します。
サンプルプログラムの動作確認まで行い、正しく接続・動作していることを確認してください。

### python3の仮想環境の作成（Raspberry PI）
```
python3 -m venv ~/RaspikePyPy3
source ~/RaspikePyPy3/bin/activate
```

### libraspike-art-pythonのインストール（Raspberry PI）
RasPike-ARTで動作するpythonライブラリをインストールします。  
https://github.com/wataniguchi/libraspike-art-python

```
pip install libraspike-art-python
```

### etrobo_pythonのインストール（Raspberry PI）
PyPyの実行環境に対してetrobo-pythonをインストールするため、ターミナルから以下のコマンドを実行します。
```
pip install etrobo_python
```

## サンプルプログラムの実行（Raspberry PI）
etrobo-pythonを使ったプログラムを作成し、PyPyを使ってこのプログラムを実行します。
例えば、`sample.py`というプログラムファイルを作成した場合、ターミナルから以下のコマンドを実行することで`sample.py`に記述されたプログラムを実行します。
```
python sample.py
```

### サンプルプログラム
```python
# 両方のモーターを回転させて直進するだけの制御プログラム
from etrobo_python import ETRobo, Motor

def go_straight(
    right_motor: Motor,
    left_motor: Motor,
) -> None:
    right_motor.set_power(50)
    left_motor.set_power(50)

(ETRobo(backend='raspike_art')
 .add_device('right_motor', device_type=Motor, port='A')
 .add_device('left_motor', device_type=Motor, port='B')
 .add_handler(go_straight)
 .dispatch(interval=0.01))
```

## PyPy3を使う場合（Raspberry PI）
通常のpython（CPython）よりも高速で動作するPyPyをインストールします。
PyPyには、いくつかのライブラリが使えないというデメリットがありますが、ループなどの標準的な動作がCPythonよりも高速になるというメリットがあります。
PyPyの実行環境を作成するためには、以下のコマンドを実行してPyPy3の仮想環境を作成します。
```
sudo apt-get install pypy3 pypy3-dev
python3 -m venv ~/RaspikePyPy3
source ~/RaspikePyPy3/bin/activate
```

`etrobo_python`モジュール、及び、`libraspike-art-python`モジュールはPyPy3環境にもインストール可能です。
ただし、`numpy`や`opencv-python`などのいくつかのモジュールはPyPy3環境では動作しないかもしれません。