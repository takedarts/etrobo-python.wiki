基本的な手順は[EV3 with MicroPython](https://www.mdstorm.com/products/Robotics/EV3/With_MicroPython_GettingStarted.html)と同じです。
ただし、[etrobo_pythonを含むEV3-MicroPythonのイメージファイル](https://github.com/takedarts/etrobo-python/releases/latest/download/ev3micropythonv200etrobosdcardimage.zip)を使用します。

## etrobo_pythonを含むEV3環境を準備
MicroPythonが動作する環境をEV3で起動させるためのmicroSDカードを作成します。
ディスクイメージの大きさは約2GBありますので、4GB以上の容量のあるmicroSDカードが必要となります。
また、microSDカードの読み書きが可能なPCを準備してください。

1. [etrobo_pythonを含むEV3-MicroPythonのイメージファイル](https://github.com/takedarts/etrobo-python/releases/latest/download/ev3micropythonv200etrobosdcardimage.zip)をPCにダウンロードします（展開する必要はありません）。
1. [balenaEtcher](https://www.balena.io/etcher/)をダウンロードし、PCにインストールします。
1. balenaEtcherを使ってイメージファイルをmicroSDカードに書き込みます。
    1. balenaEtcherを起動すると下図の画面が表示されます。
    2. 「Flash from file」をクリックし、ダウンロードしたイメージファイルを選択します。
    3. 「Select target」をクリックし、microSDカードのドライブを選択する。
    4. 「Flash!」をクリックし、microSDカードへの書き込みを開始する。

![etcher](https://user-images.githubusercontent.com/20813261/166743356-c3af07c1-f993-47f3-8987-0759fb3bc11e.png)

作成したmicroSDカードをEV3のカードスロットに差し込み、EV3の電源を入れるとev3devが起動します。
このev3dev(Linux)には、MicroPython v1.11、Pybricks v2.0、及び、etrobo_pythonモジュールがインストールされています。

## 開発エディタ(Visual Studio Code)の準備

## サンプルプログラムの実行
