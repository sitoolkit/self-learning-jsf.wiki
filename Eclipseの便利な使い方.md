## 起動構成を素早く実行する

ショートカットキーを使って起動構成を選択する方法です。APサーバーの起動・停止操作に、素早くアクセスできます。

1. 「**プロジェクト・エクスプローラー**」ビュー、または「**パッケージ・エクスプローラー**」ビューでプロジェクトフォルダを選択した状態で、ショートカットキー「**Alt + Shift + X**」をタイプします。画面右下に実行構成を選択する黄色いダイアログが表示されたら「**M**」キーをタイプします。  

    ![select-project-on-project-explorer_win10](img/準備/select-project-on-project-explorer_win10.png)
    **⇒**
    ![run-maven-build_win10.png](img/準備/run-maven-build_win10.png)

1. 「**構成の選択**」ダイアログが表示されるので、実行したい起動構成を選択し、「**Enter**」キーをタイプします。



## Getter、Setterを生成する

フィールドからGetter、Setterを自動生成する方法です。
以下の手順に従いキーボードによる操作を行うことで、マウスを使用せず素早くコードを生成することができます。

1. フィールドの宣言を記載した後、ショートカットキー「**Alt + Shift + S**」をタイプします。クイックメニューが表示されたら「**R**」キーをタイプします。

    ![generate_getter0.png](img/Eclipseの便利な使い方/generate_getter0.png)
    **⇒**
    ![generate_getter1.png](img/Eclipseの便利な使い方/generate_getter1.png)

1. 「getterおよびsetterの選択」ダイアログが表示されたら、「**↓**」「**↑**」キーをタイプしフィールドを選択、「**Space**」キーをタイプしチェックボックスにチェックを入れます。
    * getterのみ、またはsetterのみを生成したい場合は、「**→**」キーにてフィールドのリストを開き、「**getXXX()**」「**setXXX(XXX)**」チェックボックスにチェックを入れます。  

    ![generate_getter2.png](img/Eclipseの便利な使い方/generate_getter2.png)

1. チェックボックスへの入力が完了後「**Enter**」キーをタイプします。



## フィールドからコンストラクタを生成する

フィールドからコンストラクタを自動生成する方法です。
以下の手順に従いキーボード操作を行うことで、マウスを使用せず素早くコードを生成することができます。

1. フィールドの宣言を記載した後、ショートカットキー「**Alt + Shift + S**」をタイプします。クイックメニューが表示されたら「**O**」キーをタイプします。

    ![generate_getter0.png](img/Eclipseの便利な使い方/generate_getter0.png)
    **⇒**
    ![generate_constructor1.png](img/Eclipseの便利な使い方/generate_constructor1.png)

1. 「初期化するフィールド選択」のチェックボックスにチェックが入っていることを確認し「**Enter**」キーをタイプします。

    ![generate_constructor2.png](img/Eclipseの便利な使い方/generate_constructor2.png)


