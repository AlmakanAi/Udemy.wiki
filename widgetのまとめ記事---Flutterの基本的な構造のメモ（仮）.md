# main関数
## 1. Summary
Flutterのアプリが起動した際に、最初に呼び出される処理。
## 2. Point
- Flutterのコードはメイン関数内に処理を記述していく。
## 3. Code
~~~dart
import 'package:flutter/material.dart'

void main(){ 
/* MEMO: メイン関数
 この中の処理が最初に実行される。*/
  runApp(const MyApp);
}
~~~

# StatelessWidget
## 1. Summary
親widgetから値を渡される以外は不変なwidget
## 2. Point
- 不変（immutability）、静的と呼ばれる
- 全てのプロパティをfinalにする必要がある。