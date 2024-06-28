# Spring Boot入門

### OpenJDK 17のインストール
***OpenJDK***をインストールします。
JDKとはJavaソフトウエア開発をするオープンソースプロジェクトと、
Java仮想マシンのJavaVMやJavaコンパイラなどを含む開発環境・実行環境を含むJavaSEに基づいた開発ツールキットです。

今回はこの開発ツールキットのMicrosoft Build of OpenJDK17.0.x LTSをインストールしていきます。

### LTSとは
LTSとは Long Term Support の略字です。普通のバージョンよりサポートされる期間が長いバージョンにLTSが付与されます。最新バージョンで改善されたセキュリティアップデートなども含まれますので、バージョンを選ぶ時は基本的にLTSを選んでおくと良いでしょう。
執筆時点での最新バージョンは17.0.3LTSですが、今後新しいバージョンが出た場合はそちらを選択していただいて結構です。

### 前提OS(Mac)

### SpringBoot環境構築
1. JDKのインストール
Spring Bootを実行するためにはJava Development Kit（JDK）が必要です。最新のJDKをインストールします。

### Homebrewを使用したJDKのインストール
Homebrewがインストールされていない場合は、以下のコマンドをターミナルに入力してHomebrewをインストールします。
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
その後、以下のコマンドを入力してJDKをインストールします。

```
brew install openjdk
```
インストールが完了したら
```
java -version
```
で確認します。

### Spring Boot CLIのインストール
Spring Boot CLIは、Spring Bootアプリケーションの作成を簡単にするためのツールです。Homebrewを使用してインストールします。
```
brew install spring-boot-cli
```
インストールが完了したら、以下のコマンドでバージョンを確認してインストールが正しく行われたことを確認します。

- ***バージョン確認***
```
spring --version
```
# 拡張機能のインストール
VSCodeに追加します。
1.- ***Extension Pack for Javaのインストール***
Extension Pack for Java はVSCodeでJavaアプリケーションを作成・実行・デバッグするのに役に立つ一般的な拡張機能集です。

2.***Spring Boot Extension Packのインストール***
Spring Boot Extension Pack もVSCodeの拡張機能です。
SpringBootアプリケーションを開発・及びデプロイするための拡張機能集です。

3.***MaterialIconTheme***のインストール
必須ではない

### Rbenvと衝突してトラブル

新規作成をしようとしたら以下のようになってしまいました。
```
#省略
default_gemfile' /Users/hashimotonoriaki/.rbenv/versions/2.7.1/lib/ruby/gems/2.7.0/gems/bundler-2.2.4/lib/bundler/shared_helpers.rb:21:in default_gemfile': Could not locate Gemfile (Bundler::GemfileNotFound
```

### 解決法(自分の場合)
SDKMAN!を使用していない場合、SDKMAN!を使ってSpring Boot CLIをインストールしました。
1.SDKMAN!をインストールします（まだインストールしていない場合）
```
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```
2.SDKMAN!を使ってSpring Boot CLIをインストールします：
```
sdk install springboot
```

### 新規作成
上記の対応が終わって以下のコマンドで新規作成です。

```
spring init --dependencies=web アプリ名
```

- サーバー起動。今回はGradleを使用するので以下のコマンドを実行。
```
./gradlew bootRun
```



