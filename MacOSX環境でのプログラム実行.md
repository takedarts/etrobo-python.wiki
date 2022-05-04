## MacOSX環境へのインストール
### シミュレータのインストール
[ETロボコン公式のリポジトリ](https://github.com/ETrobocon/etrobo)の[Wiki](https://github.com/ETrobocon/etrobo/wiki)に書いてあるインストール方法に従ってETロボコンの開発環境（etrobo環境）とシミュレータをインストールします。

### Pythonのインストール
Pythonがインストールされていない場合はPython（バージョン3.7以上）をインストールします。
Pythonがインストールされているかどうかを確認するためにはターミナルから以下のコマンドを実行します（インストールされていればPythonのバージョン番号が表示されます）。
```
python3 --version
```

最も簡単なインストール方法は [https://www.python.org/](https://www.python.org/) からダウンロードできるインストールパッケージを使用する方法かと思います（他にも、Homebrewを使ってインストールする方法やpyenv/virtualenvを使ってインストールする方法があります）。
Pythonのインストールに成功するとターミナルからコマンド`python3`を実行できるようになります。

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

