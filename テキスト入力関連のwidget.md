# TextField
## 1. Summary
テキストフィールド作成
## 2. Points
- onChangeプロパティ
  - 文字が入力された時に実行されるメソッドを指定する
## 3. Code
```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(title: 'LayoutWidgetSample', home:  TextInputWidget());
  }
}

class TextInputWidget extends StatefulWidget {
  const TextInputWidget({super.key});

  @override
  State<TextInputWidget> createState() => _TextInputWidgetState();
}

class _TextInputWidgetState extends State<TextInputWidget> {

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('TextInput'),),
      body: TextField(
        onChanged: (String letter) {
          print(letter);
        },
      ),
    );
  }
}
```

# TextEditingControllerクラス
## 1. Summary
テキストフィールドを詳細に制御するためのクラス
## 2. Points
- TextFieldのcotrollerプロパティにTextEditingControllerのインスタンスを指定する
## 3. Code
```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(title: 'LayoutWidgetSample', home:  TextInputWidget());
  }
}

class TextInputWidget extends StatefulWidget {
  const TextInputWidget({super.key});

  @override
  State<TextInputWidget> createState() => _TextInputWidgetState();
}

class _TextInputWidgetState extends State<TextInputWidget> {
  var _controller = TextEditingController();

  @override
  void initState() {
    super.initState();
    _controller.text = '初期値';
  }

  @override
  void dispose() {
    super.dispose();
    _controller.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('TextInput'),),
      body: TextField(
        controller: _controller,
        onChanged: (String letter) {
          print(letter);
        },
      ),
    );
  }
}
```