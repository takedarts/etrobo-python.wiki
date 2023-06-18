基本的な手順は[EV3 with MicroPython](https://www.mdstorm.com/products/Robotics/EV3/With_MicroPython_GettingStarted.html)と同じです。
ただし、etrobo-pythonのミドルウェアを使用する場合は[etrobo_pythonを含むEV3-MicroPythonのイメージファイル](https://github.com/takedarts/etrobo-python/releases/latest/download/ev3micropythonv200etrobosdcardimage.zip)を使用します。

## etrobo_pythonを含むEV3環境を準備
MicroPythonが動作する環境をEV3で起動させるためのmicroSDカードを作成します。
ディスクイメージの大きさは約2GBありますので、4GB以上の容量のあるmicroSDカードが必要となります。
また、microSDカードの読み書きが可能なPCを準備してください。

1. [etrobo_pythonを含むEV3-MicroPythonのイメージファイル](https://github.com/takedarts/etrobo-python/releases/latest/download/ev3micropythonv200etrobosdcardimage.zip)をPCにダウンロードして展開します。
balenaEtcherは展開前のzipファイルからのmicroSDカードへの書き込みをサポートしていますが、展開せずに書き込みを行った場合は正常に書き込みが実行されない可能性があります。  
1. [balenaEtcher](https://www.balena.io/etcher/)をダウンロードし、PCにインストールします。
1. イメージファイル`ev3-micropython-v2.0.0-etrobo-{version}-sd-card-image.img`をbalenaEtcherを使ってイメージファイルをmicroSDカードに書き込みます（`{version}`にはetrobo-pythonのバージョン番号が入ります）。
    1. balenaEtcherを起動すると下図の画面が表示されます。
    2. 「Flash from file」をクリックし、イメージファイルを選択します。
    3. 「Select target」をクリックし、microSDカードのドライブを選択する。
    4. 「Flash!」をクリックし、microSDカードへの書き込みを開始する。

![etcher](https://user-images.githubusercontent.com/20813261/166743356-c3af07c1-f993-47f3-8987-0759fb3bc11e.png)

作成したmicroSDカードをEV3のカードスロットに差し込み、EV3の電源を入れるとev3devが起動します。
このev3dev(Linux)には、MicroPython v1.11、Pybricks v2.0、及び、etrobo_pythonがインストールされています。

## 開発エディタ(Visual Studio Code)の準備
Visual Studio Code (VSCode)にEV3と接続してプログラムを転送するための拡張機能をインストールします。

1. VSCodeの左側にある「Extensions」のアイコンをクリックします。
1. 拡張機能の検索フォームが表示されますので、「EV3」で拡張機能を検索します。
1. 「LEGO MINDSTORMS EV3 MicroPython」をインストールします。

**【注意】** VSCodeがローカルで動作していることを確認してください（例えば、Windowsのetrobo環境はリモート（WSL）で動作します）。
左下のアイコンからVSCodeの動作状況を確認できます。
左下のアイコンに「WSL」などの接続先の表示がある場合、メニューの「File > Close Remote Connection」を選択してリモートへの接続を解除してください。

![vscode1](https://user-images.githubusercontent.com/20813261/166799111-51115cd2-bbda-45ca-bbab-a246f7fc5009.png)

## サンプルプログラムの実行
プロジェクトフォルダを作成します。

1. 空のフォルダを作成します。
1. VSCodeの左側にある「Explorer」アイコンをクリックします。
1. 左側のタブにある「Open Folder」をクリックし、作成したフォルダを選択します。

![vscode2](https://user-images.githubusercontent.com/20813261/166799637-b87723d2-961d-48ad-8896-79b0fbcf6a32.png)

EV3に接続します。

1. PCとEV3をUSBケーブルで接続します。
1. VSCodeの左側にある「Explorer」アイコンをクリックします。
1. 左側のタブに表示される「EV3DEV DEVICE BROWSER」からEV3に接続します（「Click here to connect to a device」と表示されている場合はこのメッセージをクリックします）。
接続に成功した場合は青色のアイコンが表示され、EV3の情報を取得できるようになります。

![vscode3](https://user-images.githubusercontent.com/20813261/166799697-37b16d03-477f-41f9-af7d-8e78030a6f50.png)

プログラムを作成し、EV3で実行します。

1. プログラムを作成し、プログラムファイルとして保存します。
1. VSCodeの左側にある「Run and Debug」をクリックします。
1. 左側のタブに表示されている「Run and Debug」をクリックするとEV3にプログラムを転送して実行できます。
転送されたプログラムはEV3側に保存されますので、EV3のボタン操作で転送したファイルを選択することで、USBケーブルを外してもEV3に転送したプログラムを実行できます。

![vscode4](https://user-images.githubusercontent.com/20813261/166799731-7fae3edc-d083-448a-9df2-c10f4b8e7369.png)

### サンプルプログラム
```python
#!/usr/bin/env pybricks-micropython
from etrobo_python import ETRobo, Motor

def go_straight(
    right_motor: Motor,
    left_motor: Motor,
) -> None:
    right_motor.set_power(50)
    left_motor.set_power(50)

(ETRobo(backend='pybricks')
 .add_device('right_motor', device_type=Motor, port='B')
 .add_device('left_motor', device_type=Motor, port='C')
 .add_handler(go_straight)
 .dispatch(interval=0.01))
```
