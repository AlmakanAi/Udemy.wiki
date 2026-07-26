# MaterialApp
## 1. summary
アプリの土台となるwidget
## 2. Points
- マテリアルデザインを実現するように設計されている
- 様々なプロパティを含む

# Scaffold
## 1. Summary
UIの基本構成を担うwidget
## 2. Points
- AppBarというナビゲーションバーを表示するプロパティを持っている。
## 3. Code
Scaffoldの基本的な構文
~~~dart
Scaffold(
  appBar: AppBar(title: const Text('title'),),
  body : const <Widget>,
)
~~~