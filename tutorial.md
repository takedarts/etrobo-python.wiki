## Getting Started
このetrobo_pythonでは、制御ハンドラを登録した`ETRobo`オブジェクトを起動することにより、ロボットの様々なデバイスを制御するプログラムを実行します。
例えば、以下のプログラムは最も短いetrobo_pythonのプログラムです。
```python
from etrobo_python import ETRobo

def control() -> None:
    print('do something.')

etrobo = ETRobo(backend='simulator')
etrobo.add_handler(control)
etrobo.dispatch(interval=0.1, course='left')
```
3-4行目の関数`control`が実行したいプログラムであり、デバイスの制御コードなどをこの関数内に記述します。
また、このプログラムでは、6行目で`ETRobo`オブジェクトを作成し、7行目で関数`control`を制御ハンドラとして登録し、8行目でこの制御プログラムを起動しています。

制御プログラムを起動する関数`dispatch`は、制御ハンドラの実行間隔を指定する引数`interval`と、バックエンドのプログラムの設定値を指定する引数を持ちます。
上記のプログラムでは、実行間隔が0.1秒であることを引数`interval`で指定し、シミュレータの走行コースが左コースであることを引数`course`で指定してます。
ここで、バックエンドのプログラムが想定していない引数（例：EV3環境での引数`course`）を指定した場合、その引数は無視されます。

シミュレータを起動し、上記のプログラムを実行すると以下のような結果が得られます。
このプログラムを停止するためには、実行中のターミナルで`Ctrl + C`を押すか、シミュレータを終了してください。
```
Connecting to the Unity Simulator ('127.0.0.1', 54001).
Connected to the Unity Simulator.
do something.
do something.
...
```

`ETRobo`クラスの多くのメソッドは`ETRobo`オブジェクトそのものを返すので、上記プログラムの6-8行目は以下のように記述することもできます。
```python
(ETRobo(backend='simulator')
 .add_handler(control)
 .dispatch(interval=0.1, course='left'))
```

また、呼び出し可能（Callable）なオブジェクトであれば制御ハンドラとして登録できます。
例えば、以下のプログラムでは`__call__`メソッドを持つ`Control`クラスのオブジェクトを制御ハンドラとして登録しています。
```python
from etrobo_python import ETRobo

class Control:
    def __call__(self) -> None:
        print('do something.')

(ETRobo(backend='simulator')
 .add_handler(Control())
 .dispatch(interval=0.1, course='left'))
```

## デバイスの制御
`ETRobo`オブジェクトに制御対象のデバイスを登録することにより、制御ハンドラから登録したデバイスを制御できます。
`ETRobo`オブジェクトにデバイスを登録するには`add_hub`関数や`add_device`関数を使います。
以下のプログラムは本体のバッテリー電圧（mV）とカラーセンサーの観測値（RGB）を出力するプログラムです。
```python
from etrobo_python import ETRobo, ColorSensor, Hub

def control(body: Hub, sensor: ColorSensor) -> None:
    print('voltage={}, rgb={}'.format(
        body.get_battery_voltage(), sensor.get_raw_color()))

(ETRobo(backend='simulator')
 .add_hub(name='body')
 .add_device(name='sensor', device_type='color_sensor', port='2')
 .add_handler(control)
 .dispatch(interval=0.1, course='left'))
```
8行目の`add_hub`関数で本体（Hub）を制御対象として登録し、9行目の`add_device`関数でカラーセンサーを制御対象として登録しています。

関数`add_hub`や関数`add_device`では引数`name`としてデバイスの名前を指定していますが、これらの名前はデバイスオブジェクトが制御ハンドラに渡されるときの変数名になります。
上記のプログラムでは、8行目の関数`add_hub`の引数では`name='body'`となっており、9行目の関数`add_device`の引数では`name='sensor'`となっているため、3行目の制御ハンドラは引数として`body`と`sensor`を受け取るようになっています。
これらの名前と制御ハンドラの引数は必ず一致しなくてはなりません。

関数`add_device`は、`name`以外の引数として`port`と`device_type`を指定する必要があります。
引数`port`は制御対象のデバイスが接続されているポート名であり、`'A'`・`'B'`・`'1'`・`'2'`などの文字列で指定します。
また、引数`device_type`は制御対象のデバイスの種類を指定する引数で、`'motor'`や`'color_sensor'`があります。
サポートしているデバイスの種類については以下の表かAPIリファレンスを参照してください。

| デバイス | `device_type`に指定する文字列 | 制御ハンドラに渡されるオブジェクトのクラス |
|:---|:---|:---|
| モータ | `'motor'` | `etrobo_python.Motor` |
| カラーセンサ | `'color_sensor'` | `etrobo_python.ColorSensor` |
| タッチセンサ | `'touch_sensor'` | `etrobo_python.TouchSensor` |
| 超音波センサ | `'sonar_sensor'` | `etrobo_python.SonarSensor` |
| ジャイロセンサ | `'gyro_sensor'` | `etrobo_python.GyroSensor` |

*v0.2より文字列ではなくデバイスクラスを使ってデバイスの種類を指定できるようになりました。*

上記のプログラムを実行すると以下のような結果が出力されます。
```
Connecting to the Unity Simulator ('127.0.0.1', 54001).
Connected to the Unity Simulator.
voltage=8000, rgb=(117, 119, 174)
voltage=8000, rgb=(117, 118, 174)
...
```

## 異なる環境で同じプログラムを動かす
etrobo_pythonを使うと、シミュレータで動作するプログラムをほとんど変更せずにEV3などの実機で動作させることができます。
例えば、チュートリアルの最初に示したプログラムを以下ように変更するだけでEV3で実行できるプログラムとなります。
```python
#!/usr/bin/env pybricks-micropython
from etrobo_python import ETRobo

def control() -> None:
    print('do something.')

etrobo = ETRobo(backend='pybricks')
etrobo.add_handler(control)
etrobo.dispatch(interval=0.1, course='left')
```
変更した部分は1行目と7行目のみです。
1行目はEV3環境（ev3dev）で使用するインタプリタを指定しています（EV3環境で実行するためには記述することをお薦めします）。
また、7行目はバックエンドとしてEV3環境用のプログラム`pybricks`を指定しています。
ちなみに、9行目の関数`dispatch`に渡されている引数`course`はEV3環境では特に意味を持たないため無視されます。

### 異なる環境で実行するときの注意
etrobo_pythonを使うと異なる環境でも同じプログラムを動作させられます。
しかし、それぞれの動作環境が異なるとセンサが取得する値やモータの設定値も異なってくるため、同じプログラムが実行されたとしてもロボットが同じ動作をするとは限りません。
例えば、シミュレータ環境とEV3環境では、モータ・カラーセンサ・超音波センサなどの設定値や測定値が異なります。
同じプログラムを実行して同じようにロボットを制御したい場合、それぞれの環境にあわせたパラメータを用意する必要があることに注意してください（効率よく開発するためにはロジックとパラメータを分離したプログラム構成にする必要があります）。

## ライントレース
以下のプログラムは単純なライントレースをするプログラムです。
シミュレータ環境の左コースを想定したパラメータとなっています。

```python
from etrobo_python import ColorSensor, ETRobo, Motor

class LineTracer(object):
    def __call__(
        self,
        right_motor: Motor,
        left_motor: Motor,
        color_sensor: ColorSensor,
    ) -> None:
        brightness = color_sensor.get_brightness()

        if brightness > 20.0:
            right_motor.set_power(50)
            left_motor.set_power(20)
        else:
            right_motor.set_power(20)
            left_motor.set_power(50)

(ETRobo(backend='simulator')
 .add_device('right_motor', device_type='motor', port='B')
 .add_device('left_motor', device_type='motor', port='C')
 .add_device('color_sensor', device_type='color_sensor', port='2')
 .add_handler(LineTracer())
 .dispatch(interval=0.01, course='left'))
```
より複雑なライントレースプログラムが[samplesディレクトリ](https://github.com/takedarts/etrobo-python/tree/main/samples)にあります。

### 余談
ETロボコンでは、カラーセンサの測定値を基準値に近づけるようにPID制御を行うチームが多いように思います。
カラーセンサの測定値は黒白の境界からの距離と捉えて問題ないかと思いますので、このカラーセンサの測定値を基準とした方法はロボットの位置をPID制御で調整していることになります。
でも、ライントレースのときに制御したいものはロボットの位置なのでしょうか。
ライントレースで理想とするロボット制御とは何なのかをよく考えると、速くて安定したライントレースができるかもしれません（意訳：ライントレースのサンプルプログラムをあまり参考にしないでください）。