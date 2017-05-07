###  リポジトリの初期化
    cd /path/to/project/directory
    git init      //リポジトリを初期化，.gitフォルダが出来る
    git add .     //ディレクトリ以下のファイル・フォルダを全部追加
    git commit -m "first commit"      //コミット
    git remote add origin https://github.com/okudakazuma/sharelatexCJK.git      //リモートリポジトリを追加?
    git push -u origin master      //変更を保存
### ファイルを更新したり追加したりしたら
    git add -u  //変更されたファイルを追加する
    git commit -m "comment including the reason of change" 
    git push -u origin master      //変更を保存