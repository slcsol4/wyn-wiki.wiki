### データベース作成
- 新しい接続を作成する
  - 「新しい接続」をクリック  
      rootのパスワードを入力する
　![image](https://user-images.githubusercontent.com/117802767/211716487-72d4de81-0112-444f-82aa-e50bedbbe0d6.png)
  - 「テスト接続」をクリック  
      ドライバをダウンロードして、正常に接続できることを確認
  - 「終了」をクリック

- sol4dbを作成する
  - 「新しく作る　データベース」をクリック、「sol4db」を作成
　![image](https://user-images.githubusercontent.com/105488296/205189928-fa175eec-ef06-429b-ad92-84255d111d2e.png)

- ユーザーを作成する
  - 「新しく作る　ユーザー」をクリック、  
      UserName:「ユーザー名（任意）」・Host：「localhost」・password：「（任意）」を指定
　![image](https://user-images.githubusercontent.com/105488296/205190599-753ad57d-9e05-4daf-bb4f-3a316b30d9a4.png)

  - 権限を付与する  
  ※すべてのテーブルに対して、全ての権限を付与する  
  （本来はselect,deleteなど特定の権限のみ付与するのが望ましいが、今回はALLで）
　![image](https://user-images.githubusercontent.com/105488296/205192080-92a7a054-9408-45ac-8c5d-0180efb4fe78.png)

- ドライバのプロパティの設定を確認する (編集-接続）
  - 「allowPublicKeyRetrieval」：true、「useSSL」：falseになっていたらOK
　![image](https://user-images.githubusercontent.com/105488296/205192896-71d2b0bf-9cfe-4945-9f48-a02e39886c81.png)






　
