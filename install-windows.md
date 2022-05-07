## Windows環境へのインストール
### シミュレータのインストール
[ETロボコン公式のリポジトリ](https://github.com/ETrobocon/etrobo)の[Wiki](https://github.com/ETrobocon/etrobo/wiki)で説明されているインストール方法に従ってETロボコンの開発環境（etrobo環境）とシミュレータをインストールします。

### pythonのインストール
etrobo環境（WSL）にpythonがインストールされていない場合はpython（バージョン3.7以上）をインストールします。
また、pipコマンドがインストールされていない場合はpipをインストールします。

pythonとpipをインストールするにはVisual Studio Code (VSCode)のターミナルを開きます。
VSCodeの左下にある「Manage」アイコンから「Command Palette」を選択して「Create New Terminal」を実行するか、「Ctrl + Shift + @」キーを押すとVSCodeのターミナルが起動します。
このとき、VSCodeがetrobo環境（WSL:Ubuntu）に接続していることを確認してください。

![vscode](https://user-images.githubusercontent.com/20813261/166888422-32aba0f6-1945-447e-813d-175157952e53.png)

以下のコマンドをVSCodeのターミナルから実行するとetrobo環境にpythonをインストールします。
実行するとパスワードの入力を求められますので**WSL:Ubuntuに設定したパスワード**を入力してください。
```
sudo apt install python3
```

また、以下のコマンドをターミナルから実行するとetrobo環境にpipをインストールします。
```
sudo apt install python3-pip
```

### etrobo_pythonのインストール
ターミナルから以下のコマンドを実行するとetrobo_pythonをインストールします。
```
pip3 install etrobo_python 
```

## サンプルプログラムの実行
### シミュレータの起動
etrobo環境でコマンド`sim`を実行するとシミュレータが起動します。
シミュレータが起動すると以下のような画面が表示されます。

![simulator](https://user-images.githubusercontent.com/20813261/166888458-20d09ff0-4fac-40ca-a828-f755549fade0.png)

### プログラムの実行
etrobo環境でpythonの制御プログラムを作成します。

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

シミュレーションを停止するためにはプログラム実行中のターミナルで`Ctrl + C`を押すか、シミュレータを終了させてください。
