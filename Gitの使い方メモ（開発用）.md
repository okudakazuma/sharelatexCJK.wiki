###  リポジトリの初期化
    cd /path/to/project/directory
    git init   //リポジトリを初期化，.gitフォルダが出来る
    git add .   //ディレクトリ以下のファイル・フォルダを全部追加
    git commit -m "first commit"   //コミット
    git remote add origin https://github.com/okudakazuma/sharelatexCJK.git   //リモートリポジトリを追加?
    git push -u origin master   //変更を保存
### ファイルを更新したり追加したりしたら
    git add .   //変更されたファイルをインデックスに追加する
    git commit -a -m "comment including the reason of change"  //aオプションで追加ファイルをコミット
    git push -u origin master   //変更を保存