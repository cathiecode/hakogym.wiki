## 構成
- 計時システムは計測/保存をローカルで、表示をGoogle スプレッドシート上で行っている。 

### ローカル
計時システムのローカルアプリケーションはいくつかのプロセスに分割されて実装されている。

- Service Manager(`service-manager`)
  - 計時システムを構成するマイクロサービス群の起動/管理

- Main (`time-measurement-system`)
  - 出走待ち行列の管理(`pending_car_queue`モジュール)
  - 出走中車両の保持(`running_observer`モジュール)
  - 記録の保持(`records`モジュール)

- Google spreadsheet sync (`time-measurement-system-google-spreadsheet-sync`)
  - Google スプレッドシートへの記録の反映

- Sensor IO (`time-measurement-system-sensor-io`)
  - 光電管からのシリアル通信をMainに中継
  - シリアルが落ちたときに影響が波及しないようにするため

- GUI (`time-measurement-system-gui`)
  - アプリケーションの操作画面
