# State
## 1. Summary
動的に変化する画面要素のある状態のこと
## 2. Points
- StatelessWidgetとStatefulWidget

# StatelessWidget
## 1. Summary
Stateを持たないwidget
## 2. Points
- buildメソッドは一回しか実行されない。
- setStateメソッドを持たず、状態が上書きされない。

# StatefulWidget
## 1. Summary
Stateを持つwidget
## 2. Points
- setStateメソッドを実行することで何回でも状態を上書きできる。
- 状態が変化するたびにStateクラスのbuildメソッドが実行される。