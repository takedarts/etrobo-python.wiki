**etrobo_python.etrobo.py**
```
NAME
    etrobo

CLASSES
    builtins.object
        ETRobo
    
    class ETRobo(builtins.object)
     |  ETRobo(backend: str) -> None
     |  
     |  Methods defined here:
     |  
     |  __init__(self, backend: str) -> None
     |      ロボットを制御するためのオブジェクトを作成する。
     |      実行環境に適したバックエンドプログラムを指定すること。
     |      
     |      バックエンドプログラム:
     |          simulator: Unityのシミュレータ環境でのロボット制御
     |          pybricks: micropythonを使ったEV3ロボットの制御
     |          raspike: micropythonを使ったRasPikeロボットの制御（未実装）
     |      
     |      例:
     |          制御対象としてHUBタイプのデバイス「body」とmotorタイプのデバイス「motor1」を登録した場合、
     |          制御ハンドラには Hubオブジェクトが引数「body」として、Motorオブジェクトが引数「motor1」として渡される。
     |      
     |          def motor_handler(
     |              body: etrobo_python.Hub,
     |              motor1: etrobo_python.Motor,
     |          ) -> None:
     |              ...
     |      
     |          etrobo = ETRobo(backend)
     |          etrobo.add_hub('body')
     |          etrobo.add_device('motor1', device_type='motor', port='A')
     |          etrobo.add_handler(motor_handler)
     |      
     |      Args:
     |          backend: バックエンドプログラムの名前
     |  
     |  add_device(self, name: str, device_type: str, port: str) -> 'ETRobo'
     |      制御対象となるデバイスを登録する。
     |      ここで登録されたデバイスオブジェクトは制御ハンドラに引数として渡される。
     |      
     |      制御デバイスは以下のものをサポートしている:
     |          motor, color_sensor, touch_sensor, sonar_sensor
     |      
     |      Args:
     |          name: 制御オブジェクトの名前（handlerに渡される引数名）。
     |          device_type: 制御デバイスの種類
     |          port: 制御デバイスを接続しているポート
     |      
     |      Returns:
     |          このオブジェクト
     |  
     |  add_handler(self, handler: Callable[..., NoneType]) -> 'ETRobo'
     |      制御ハンドラを登録する。
     |      ここで登録された制御ハンドラは、制御プログラムの実行開始後に指定された間隔で実行される。
     |      
     |      Args:
     |          handler: 制御ハンドラ
     |      
     |      Returns:
     |          このオブジェクト
     |  
     |  add_hub(self, name: str) -> 'ETRobo'
     |      制御対象としてHubを登録する。
     |      このメソッドが実行された場合、Hubオブジェクトが制御ハンドラに引数として渡される。
     |      
     |      Args:
     |          name: 制御オブジェクトの名前（handlerに渡される引数名）。
     |      
     |      Returns:
     |          このオブジェクト
     |  
     |  dispatch(self, interval=0.01, **kwargs) -> None
     |      制御プログラムを実行する。
     |      
     |      Args:
     |          interval: 制御ハンドラの実行間隔
     |          kwargs: バックエンドプログラムに渡される引数
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
```

**etrobo_python.device.py**
```
NAME
    device

CLASSES
    builtins.object
        ColorSensor
        GyroSensor
        Hub
        Motor
        SonarSensor
        TouchSensor
    
    class ColorSensor(builtins.object)
     |  Methods defined here:
     |  
     |  get_ambient(self) -> int
     |      環境光の測定値を返す。
     |      
     |      Returns:
     |          環境光の測定値。
     |  
     |  get_brightness(self) -> int
     |      反射光の測定値を返す。
     |      
     |      Returns:
     |          反射光の測定値。
     |  
     |  get_raw_color(self) -> Tuple[int, int, int]
     |      RGBの測定値を返す。
     |      
     |      Returns:
     |          測定された(Red, Green, Blue)の値。
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class GyroSensor(builtins.object)
     |  Methods defined here:
     |  
     |  get_angle(self) -> int
     |      ジャイロセンサで測定された現在の角度を返す。
     |      
     |      Returns:
     |          測定された現在の角度（単位はdeg）。
     |  
     |  get_angler_velocity(self) -> int
     |      ジャイロセンサで測定された角速度を返す。
     |      
     |      Returns:
     |          測定された角速度（単位はdeg）。
     |  
     |  reset(self) -> None
     |      ジャイロセンサの角速度を0度にセットする。
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class Hub(builtins.object)
     |  Methods defined here:
     |  
     |  get_battery_current(self) -> int
     |      バッテリーの出力電流を返す。
     |      シミュレータ環境の場合は常に200mAを返す。
     |      
     |      Return:
     |          バッテリーの出力電流（単位はmA）。
     |  
     |  get_battery_voltage(self) -> int
     |      バッテリーの出力電圧を返す。
     |      シミュレータ環境の場合は常に8000mVを返す。
     |      
     |      Return:
     |          バッテリーの出力電圧（単位はmV）。
     |  
     |  get_time(self) -> float
     |      現在時刻を返す。
     |      シミュレータ環境の場合は、シミュレータ上での時刻を返す。
     |      
     |      Returns:
     |          現在時刻（単位は秒）。
     |  
     |  play_speaker_tone(self, frequency: int, duration: float) -> None
     |      スピーカーからビープ音を鳴らす。
     |      シミュレータ環境の場合は何もしない。
     |      
     |      Args:
     |          frequency: ビープ音の周波数。
     |          duration: 音を鳴らす時間（単位は秒）。
     |  
     |  set_led(self, color: str) -> None
     |      LEDの発光色を設定する。
     |      発光色の名前は black, red, green, orange のいずれか。
     |      
     |      Args:
     |          color: LEDの発光色の名前。
     |  
     |  set_speaker_volume(self, volume: int) -> None
     |      スピーカーの音量を設定する。
     |      シミュレータ環境の場合は何もしない。
     |      
     |      Args:
     |          volume: スピーカーの音量（単位は%）。
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class Motor(builtins.object)
     |  Methods defined here:
     |  
     |  get_count(self) -> int
     |      モーターの回転角度を返す。
     |      
     |      Returns:
     |          モーターの回転角度（単位はdeg）。
     |  
     |  reset_count(self) -> None
     |      モータの回転角度の値を0に設定する。
     |  
     |  set_brake(self, brake: bool) -> None
     |      ブレーキモードを設定する。
     |      
     |      Args:
     |          brake: Trueを指定した場合はブレーキモードとなる。
     |  
     |  set_power(self, power: int) -> None
     |      モーターの回転力を設定する。
     |      
     |      Args:
     |          power: モーターの回転力。
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class SonarSensor(builtins.object)
     |  Methods defined here:
     |  
     |  get_distance(self) -> int
     |      超音波信号によって測定された物体までの距離を返す。
     |      
     |      Returns:
     |          超音波信号によって測定された物体までの距離（単位はmm）。
     |  
     |  listen(self) -> bool
     |      超音波信号の受信状況を返す。
     |      
     |      Returns:
     |          超音波信号を受信できていればTrue。
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class TouchSensor(builtins.object)
     |  Methods defined here:
     |  
     |  is_pressed(self) -> bool
     |      タッチセンサの測定値を返す。
     |      
     |      Returns:
     |          タッチセンサが押されていればTrue。
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
```