## MacOSX環境へのインストール
### シミュレータのインストール
[ETロボコン公式のリポジトリ](https://github.com/ETrobocon/etrobo)の[Wiki](https://github.com/ETrobocon/etrobo/wiki)で説明されているインストール方法に従ってETロボコンの開発環境（etrobo環境）とシミュレータをインストールします。

### pythonのインストール
pythonがインストールされていない場合はpython（バージョン3.7以上）をインストールします。
pythonがインストールされているかどうかを確認するためにはターミナルから以下のコマンドを実行します（インストールされていればpythonのバージョン番号が表示されます）。
```
python3 --version
```

最も簡単なインストール方法は [https://www.python.org/](https://www.python.org/) からダウンロードできるインストールパッケージを使用する方法かと思います（他にも、Homebrewを使ってインストールする方法やpyenv/virtualenvを使ってインストールする方法があります）。
pythonのインストールに成功するとターミナルからコマンド`python3`を実行できるようになります。

### etrobo_pythonモジュールのインストール
ターミナルから以下のコマンドを実行することでetrobo_pythonモジュールをインストールします。
```
pip3 install etrobo_python 
```

## サンプルプログラムの実行
### シミュレータの起動
etrobo環境でコマンド`sim`を実行するか、`/Applications/etrobosim`にインストールされているアプリケーションを実行するとシミュレータが起動します。
シミュレータが起動すると以下のような画面が表示されます。

<img width="300" alt="simulator" src="https://user-images.githubusercontent.com/20813261/166642424-0cf4cbbc-ad2b-42a9-b031-0aa5c7ab066f.png">

### プログラムの実行
VSCodeやエディタを使ってpythonの制御プログラムを作成します。

```python
# 両方のモーターを回転させて直進するだけの制御プログラム
from etrobo_python import ETRobo, Motor

def go_straight(
    right_motor: Motor,
    left_motor: Motor,
) -> None:
    right_motor.set_power(50)
    left_motor.set_power(50)

(ETRobo(backend='simulator')
 .add_device('right_motor', device_type='motor', port='B')
 .add_device('left_motor', device_type='motor', port='C')
 .add_handler(go_straight)
 .dispatch(course='left', interval=0.01))
```

制御プログラムを保存したファイル名を`sample.py`とすると、ターミナルから以下のコマンドを実行することでシミュレーションを開始します。

```
python3 sample.py
```

シミュレーションを停止するためにはプログラム実行中のターミナルで`Ctrl-C`を押すか、シミュレータを終了させてください。