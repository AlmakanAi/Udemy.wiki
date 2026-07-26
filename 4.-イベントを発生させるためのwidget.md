# StatefulWidget
## 1. Summary
動的なwidgetのベースとなるwidget
## 2. Points
- StatelessWidgetの対
- createState()メソッドをオーバーライドして状態を保持しなければならない。
## 3. Code
```dart
import "package:flutter/material.dart";

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'StateFullWidgetSample',
      home: const MyHomePage(),
    );
  }
}

class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key});

  @override
  State<MyHomePage> createState() => _MyHomePageState(); // MEMO: アロー演算子
}

class _MyHomePageState extends State<MyHomePage> { // MyHomePageに対応するState
  int _counter = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(child: Text('$_counter')),
      floatingActionButton: FloatingActionButton(
        onPressed: () { // タップ時の処理
          setState(() {
            _counter++;
          });
        },
        tooltip: 'Increment', // 長押し時の表示説明テキスト
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

# FloatingActionButton
## 1. Summary
FAB(Floating Action Button)のwidget
## 2. Point
- Scaffoldのプロパティとして実装するwidget
- 画面右下に表示されるボタン
## 3. Code
StatefulWidgetのCodeを参照

# Button系統のwidget
## 1. Summary
画面要素にタップイベントを追加できるwidget
## 2. Points
- FABとの違いはScaffoldのbodyプロパティ内に配置するところ
- TextButton
  - 文字列
  - 平面的
- ElevatedButton
  - 文字列
  - 立体的
- OutlinedButton
  - 文字列
  - 平面的でアウトライン有り
- IconButton
  - マテリアルデザインに準拠したアイコン
## 3. Code
```dart
import "package:flutter/material.dart";

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'StateFullWidgetSample',
      home: const MyHomePage(),
    );
  }
}

class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key});

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  int _counter = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(
                '$_counter',
              style: TextStyle(
                fontSize: 30,
              ),
            ),
            TextButton(
              onPressed: () {
                setState(() {
                  _counter += 2;
                });
              },
              child: const Text('+2'),
            ),
            ElevatedButton(
                onPressed: (){
                  setState(() {
                    _counter += 3;
                  });
                },
                child: Text('+3')
            ),
            OutlinedButton(
                onPressed: (){
                  setState(() {
                    _counter += 4;
                  });
                },
                child: Text('+4')
            ),
            IconButton(
                onPressed: (){
                  setState(() {
                    _counter += 5;
                  });
                },
                icon: Icon(Icons.add),
            )
          ]
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          setState(() {
            _counter++;
          });
        },
        tooltip: 'Increment',
        child: const Icon(Icons.add),
      ),
    );
  }
}
```