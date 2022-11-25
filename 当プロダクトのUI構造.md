## 考え方
![image](https://user-images.githubusercontent.com/83077586/203898368-299e192c-14d5-42b1-b7e9-b163edb4ca32.png)

## 構造まとめ
|分類|役割|API呼び出しの可否|再利用性|
|-|-|-|-|
|view|URLで表示するページ。画面遷移の単位と考える|-|なし|
|content|partsやatomsで形成して用途が明確なもの。pagesが利用するもの。所謂、ザブトン|OK|一応再利用可能だが、難しい|
|parts|再利用がある複数タグのもの、または特定のcontentで利用するもの|OK|可能|
|atoms|画面要素の最小単位。ここではvuetifyもatomsに該当するものと考えてよい。|-|可能|

## 参考
- [AtomicDesign](https://qiita.com/d2cid-kimura/items/4aee84da42131f40b808)
  - 当プロダクトでの考え方と上記は少し異なるが、一応参考にした