eclipseでのプロジェクトのインポートについて記載する。

# プラグイン
- Gradle IDE Pack (Eclipse Marketplaceからインストール)
![Gradle IDE Pack](images/import-to-Eclipse/gradle_ide_pack.png)

- lombok ([Project Lombok](https://projectlombok.org)からダウンロードしたlombok.jar実行でインストール)

# インポート
1. [File]-[Import]
2. [Git]-[Project from Git]を選択してNext
3. [Clone URI]を選択してNext
4. URIを指定してNext
![git_project_uri](images/import-to-Eclipse/git_project_uri.png)
5. masterを選択してNext(デフォルトから選択変更不要のはず)
6. clone先を指定してNext
![git_clone](images/import-to-Eclipse/git_clone.png)
7. [Import as general project]を選択してNext
8. プロジェクト名に[todoapp]を指定してFinish
9. Package Explorerの[todoapp]のコンテキストメニュー(右クリック)で、[Configure]-[Convert to Gradle(STS) Project]

# ビルド
1. postgresサーバ起動する(`pg_ctl start -l ログファイル名`, 既に起動していれば不要)
2. [Window]-[Show View]-[Others]からGradle Tasksを選択する
![show_view_others](images/import-to-Eclipse/show_view_others.png)
3. [Gradle Tasks]タブで[build]を選択して[Run a task]
![gradle_tasks](images/import-to-Eclipse/gradle_tasks.png)

# 実行
1. [Gradle Tasks]タブで[bootRun]を選択して[Run a task]実行
