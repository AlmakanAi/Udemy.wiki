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
## 3. Code
~~~dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MixedJuice extends StatelessWidget {
  final String firstFruit;
  final String secondFruit;

  const MixedJuice({
    super.key,
    required this.firstFruit, // 親から果物1をもらう
    required this.secondFruit, // 親から果物2をもらう
  });

  @override
  Widget build(BuildContext context) {
    return Text(
      '$firstFruit と $secondFruit のジュース', // 親からもらった果物1と果物2を代入する
      style: const TextStyle(fontSize: 24),
    );
  }
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: Scaffold(
        body: Center(
          child: MixedJuice(  // 果物1=りんご,果物2=バナナを渡す
            firstFruit: 'りんご',
            secondFruit: 'バナナ',
          ),
        ),
      ),
    );
  }
}
~~~

# StatefullWidget
