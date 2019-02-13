【2/13 打ち合わせ内容】
* メソッド名は、Octokitのメソッド名をラップしたもので命名。

* 当初想定した「getUsersUserNameRepos」「getUserNameRepositoryName」は<br/>
  方針が変わり作成しない。

* 「getUsersUserNameRepos」「getUserNameRepositoryName」に相当するメソッドは<br/>
  利用者がコントローラーの部分でprivateメソッドを定義する。<br/>
  皆んなが使う場合は別途検討する。

* collaborators以外は動作検証を実施済み

* Railsキャッシュは、インスタンス変数なので別ページで影響ないはず...。