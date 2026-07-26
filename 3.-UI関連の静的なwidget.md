# Text
## 1. Summary
文字列のwidget
## 2. Points
- styleプロパティで文字列のスタイルを指定する
  - TextStyleクラスを渡すことで値を設定する。
## 3. Code
~~~dart
import 'package:flutter/material.dart';

void main(){
  runApp(const MyApp());
}

class MyApp extends StatelessWidget{
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      title: 'ui_sample',
      home:Scaffold(
        body: Center(
          child: TextSample(sample: 'TextSample'),
        )
      ),
    );
  }
}

class TextSample extends StatelessWidget {
  final String sample;

  const TextSample({
    super.key,
    required this.sample,
  });

  @override
  Widget build(BuildContext context) {
    return Text(
        sample,
        style: TextStyle(
            fontSize: 18,
            fontStyle: FontStyle.italic,
            // MEMO: FontStyleクラスのプロパティ
            fontWeight: FontWeight.bold,
            // MEMO: FontWeightクラスのプロパティ
            fontFamily: 'NotoSansJP',
            color: Colors.blue,
            // MEMO: Colorsクラスのプロパティ
            backgroundColor: Colors.yellow
        )
    );
  }
}
~~~

# Icon
## 1. Summary
Flutter SDKに予め用意されているアイコン画像のwidget
## 2. Point
- マテリアルデザインに準拠したアイコンが用意されている。
## 3. Code
~~~dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      title: 'IconSample',
      home: Scaffold(
        body: Center(
          child: Row( 
          // MEMO: 複数の子widgetを横並びに配置するためのwidget
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Icon(Icons.add, size: 40),
              Icon(Icons.settings, size: 40),
              Icon(Icons.menu, size: 40),
              Icon(Icons.arrow_back_ios, size: 40),
            ],
          ),
        ),
      ),
    );
  }
}

# Image
## Summary
画像のwidget