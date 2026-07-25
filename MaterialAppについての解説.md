# MaterialApp
## summary
アプリの土台となるwidget
## Points
- マテリアルデザインを実現するように設計されている
- 様々なプロパティを含む

# Scaffold
UIの基本構成を担うwidget
## Points
- AppBarというナビゲーションバーを表示するプロパティを持っている。
## Code
Scaffoldの基本的な構文
~~~dart
Scaffold(
  appBar: AppBar(title: const Text('title'),),
  body : const <Widget>,
)
~~~