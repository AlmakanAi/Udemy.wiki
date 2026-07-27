# Container
## 1. Summary
widgetを配置するためのwidget
## 2. Points
- HTMLにおけるdiv要素
## 3. Code
```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'LayoutWidgetSample',
      home: const MyPageHome(),
    );
  }
}

class MyPageHome extends StatelessWidget {
  const MyPageHome({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Container(
          color: Colors.deepOrange,
          width: 100,
          height: 50,
          child: Text('SampleText'),
        )
      ),
    );
  }
}
```

# Center
## 1. Summary
子供widgetを上下左右中央寄せする
## 2. Points
- Centerの親widgetに対して、Centerの子widgetが中央寄せされる。

# Column
## 1. Summary
複数の子widgetを縦並びで配置する
## 2. Points
- 子供widgetとはchildプロパティではなくchildrenプロパティに指定する。
  - `children: []`のように配列として複数の子供プロパティを指定する。
## 3. Code
```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'LayoutWidgetSample',
      home: const MyPageHome(),
    );
  }
}

class MyPageHome extends StatelessWidget {
  const MyPageHome({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text("LayoutSample")),
      body: Center(
        child:Column(
          children:[
            Text('first row'),
            Text('second row'),
            Text('third row'),
          ]
        )
      ),
    );
  }
}
```

# Row
## 1. Summary
複数の子widgetを横並びで配置する
## 2. Points
- Columnとセット

# SingleChildScrollView
## 1. Summary
見切れた子widgetをスクロールできるようにする
## 2. Code
```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(title: 'LayoutWidgetSample', home: const MyPageHome());
  }
}

class MyPageHome extends StatelessWidget {
  const MyPageHome({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text("LayoutSample")),
      body: SingleChildScrollView(
        child: Center(
          child: Column(
            children: [
              Container(
                height: 300,
                width: 100,
                color: Colors.red,
                child: Text('first container'),
              ),
              Container(
                height: 300,
                width: 100,
                color: Colors.green,
                child: Text('second container'),
              ),
              Container(
                height: 300,
                width: 100,
                color: Colors.blue,
                child: Text('third container'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

# ListView
## 1. Summary
複数の子widgetを配置して、見切れた部分をスクロールできる
## 2. Points
- SingleScrollViewとの違いはchildrenプロパティを持つこと
  - ColumnやrRowを子要素に配置することなしに、複数のwidgetを配置できる。
- ListViewの子要素はListViewの幅一杯に広がる
## 3. Code
```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(title: 'LayoutWidgetSample', home: const MyPageHome());
  }
}

class MyPageHome extends StatelessWidget {
  const MyPageHome({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text("LayoutSample")),
      body: Center(
        child: ListView(
          children: [
            Container(
              height: 300,
              color: Colors.red,
              child: Text('first container'),
            ),
            Container(
              height: 300,
              color: Colors.green,
              child: Text('second container'),
            ),
            Container(
              height: 300,
              color: Colors.blue,
              child: Text('third container'),
            ),
          ],
        ),
      ),
    );
  }
}
```

# GridView
## 1. Summary
子widgetをグリッドレイアウトする
## 2. Points
- グリッドレイアウト
  - 画面要素をマス目状に配置するレイアウト
- GridView.count widget
  - いくつ並べるか
- GridView.extent widget
  - 横幅を指定して、可能なだけ配置
## 3. Code 1
~~~dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(title: 'LayoutWidgetSample', home: const MyPageHome());
  }
}

class MyPageHome extends StatelessWidget {
  const MyPageHome({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text("LayoutSample")),
      body: GridView.count(
        crossAxisCount: 2,
        children: [
          Container(
            height: 300,
            color: Colors.red,
            child: Text('first container'),
          ),
          Container(
            height: 300,
            color: Colors.green,
            child: Text('second container'),
          ),
          Container(
            height: 300,
            color: Colors.blue,
            child: Text('third container'),
          ),
        ],
      ),
    );
  }
}
~~~
## 4. Code 2
```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(title: 'LayoutWidgetSample', home: const MyPageHome());
  }
}

class MyPageHome extends StatelessWidget {
  const MyPageHome({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text("LayoutSample")),
      body: GridView.extent(
        maxCrossAxisExtent: 100,
        children: [
          Container(
            height: 300,
            color: Colors.red,
            child: Text('first container'),
          ),
          Container(
            height: 300,
            color: Colors.green,
            child: Text('second container'),
          ),
          Container(
            height: 300,
            color: Colors.blue,
            child: Text('third container'),
          ),
        ],
      ),
    );
  }
}
```

# ListTile
## 1. Summary
リストの一つの項目を作る
## 2. Points
- ListViewとセットで使う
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
    return MaterialApp(title: 'LayoutWidgetSample', home: const FruitListWidget());
  }
}

class FruitListWidget extends StatelessWidget {
  const FruitListWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title:Text('FruitList')),
      body: ListView(
        children: [
          ListTile(
            leading: Icon(Icons.circle),
            title: Text('Apple'),
            subtitle: Text('red'),
          ),
          ListTile(
            leading: Icon(Icons.circle),
            title: Text('Banana'),
            subtitle: Text('yellow'),
          ),
          ListTile(
            leading: Icon(Icons.circle),
            title: Text('Grape'),
            subtitle: Text('purple'),
          )
        ],
      )
    );
  }
}
```