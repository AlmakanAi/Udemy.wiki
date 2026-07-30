# AlertDialog
## 1. Summary
- アラートダイアログを表示する
## 2. points
- アラートダイアログもスタック管理によって制御される。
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
      title: 'Login',
      theme: ThemeData(colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple)),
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
  final _loginButtonText = 'ログインする';
  final _signInButtonText = '新規登録をする';
  final _passwordButtonText = 'パスワードを忘れた方はこちら';

  final _loginMessage = 'ログインしました。';
  final _signInMessage = '新規登録しました。';
  final _passwordMessage = 'パスワードを変更しました。';

  void _showServiceMessage(String message) {
    showDialog(
      context: context,
      builder: (context) {
        return AlertDialog(
          title: Text(message),
          actions: [
            TextButton(
              onPressed: () {
                Navigator.of(context).pop();
              },
              child: Text('Close'),
            ),
          ],
        );
      },
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Flutter Demo Home Page'),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            ElevatedButton(
              onPressed: () {
                _showServiceMessage(_loginMessage);
              },
              child: Text(_loginButtonText),
            ),
            ElevatedButton(
              onPressed: () {
                _showServiceMessage(_signInMessage);
              },
              child: Text(_signInButtonText),
            ),
            TextButton(
              onPressed: () {
                _showServiceMessage(_passwordMessage);
              },
              child: Text(_passwordButtonText),
            ),
          ],
        ),
      ),
    );
  }
}
```
# BottomNavigationBar
## 1. Summary
画面下部にナビゲーションメニューを配置するときに使う
## 2. points
-  ルーティングではなく、状態として実装する。
-  onTapのコールバックの引数には自動的にタップされた配列のインデックスが渡される。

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
    return const MaterialApp(title: 'BottomNavigatorBar App', home: HomePage());
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  int _selectedIndex = 0;

  static const List<Widget> _pageItems = <Widget>[
    Text('First'),
    Text('Second'),
    Text('Third'),
  ];

  void _onNavigationItemTapped(int index) {
    setState(() {
      _selectedIndex = index;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('BottomNavigationBar')),
      body: Center(child: _pageItems.elementAt(_selectedIndex)),
      bottomNavigationBar: BottomNavigationBar(
        items: const [
          BottomNavigationBarItem(icon: Icon(Icons.home), label: 'First'),
          BottomNavigationBarItem(icon: Icon(Icons.business), label: 'Second'),
          BottomNavigationBarItem(icon: Icon(Icons.school), label: 'Third'),
        ],
        currentIndex: _selectedIndex,
        selectedItemColor: Colors.orangeAccent,
        onTap: _onNavigationItemTapped,
      ),
    );
  }
}
```