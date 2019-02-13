【2/13 打ち合わせ内容】
* メソッド名は、Octokitのメソッド名をラップしたもので命名。
* 当初想定した「getUsersUserNameRepos」「getUserNameRepositoryName」は方針が変わり作成しない。
　「getUsersUserNameRepos」「getUserNameRepositoryName」に相当するメソッドは利用者がコントローラーの部分で
　privateメソッドを定義する。皆んなが使う場合は別途検討する。
* collaborators以外は動作検証を実施済み
* Railsキャッシュは、インスタンス変数なので別ページで影響ないはず...。