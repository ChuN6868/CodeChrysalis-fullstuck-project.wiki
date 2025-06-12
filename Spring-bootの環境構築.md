# JDKの環境変数設定
## jdkのインストール
jdkのインストール方法は主に下記の３種類
* OpenJDKやOracleJDKのホームページからインストール
* Jabba経由でのインストール（WindowsのJDKバージョン管理ツール）
* sdkman経由でのインストール（LinuxのJDKバージョン管理ツール）

## Microsoft公式のOpenJDKの場合
Azureとの相性の良さからMSのOpenJDKを使用。

### 公式からmsiファイルをダウンロード
[Microsoftの公式ホームページ](https://learn.microsoft.com/ja-jp/java/openjdk/download)からWindows向けのJDKをダウンロード（X64のmsiファイル）
![image](https://github.com/user-attachments/assets/7a20f31a-66a8-4fcd-b0ea-d92a39d97748)

### msiファイルの実行
基本的にデフォルト設定のまま進めていくが、カスタムセットアップの画面で「set JAVA_HOME variable」をクリックし、ローカルハードドライブに全てインストールを選択。  
この設定をすることで自動的に環境変数にJAVA_HOMEのPathを通すことができる。

### JDKの確認
下記コマンドを実行し、JDKのバージョンが表示されるかを確認する
```
java -version
```


## sdkmanの場合
JDKの切り替えのしやすさと、CLI UIの見やすさからWSLでsdkmanを導入する。
※と思っていたが、sdkmanで入れたSDKはLinux仮想環境上にしか入らないので、Windows端末でやるには不適切。
※sdkmanにはzipとunzipコマンドが必要なので、入っていなくてエラーが出たら下記のコマンドで入れる
```
sudo apt update
sudo apt install unzip zip
```

### sdkmanインストール
sdkmanは下記のコマンドでインストール
```
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

インストールが完了したら下記のsdkコマンドが実行可能となる
```
sdk list java        # 利用可能なJDKの一覧表示
sdk install java 17  # JDK 17のインストール
sdk use java 17      # 一時的にJDK 17を使用
sdk default java 17  # デフォルトのJDKを17に設定
```

よく分からんが生成AIでは下記のような永続化の注意事項もコメントしてくれた
```
source ~/.sdkman/bin/sdkman-init.sh を毎回手動で実行しないために、~/.bashrc や ~/.zshrc に以下を追記しておくと便利です：

### SDKMAN! 初期化
[[ -s "$HOME/.sdkman/bin/sdkman-init.sh" ]] && source "$HOME/.sdkman/bin/sdkman-init.sh"
```

### pathを通す

Java の JDK（Java Development Kit）のパスを「通す」とは、環境変数に JDK のパスを設定することで、ターミナルやコマンドプロンプトから java や javac コマンドを使えるようにすることです。

OSによってやり方が異なるので、それぞれ説明します。

✅ Windows の場合（例：JDK 17）
1. JDK のインストール先を確認  
たとえば：
```
C:\Program Files\Java\jdk-17
```
2. 環境変数の設定手順
Windowsキー + R → 「sysdm.cpl」入力して Enter  
「システムのプロパティ」画面の「詳細設定」タブを開く  
「環境変数」ボタンをクリック  
「システム環境変数」セクションで以下を設定：  

* JAVA_HOME を追加
  * 変数名：JAVA_HOME
  * 変数値：C:\Program Files\Java\jdk-17

* Path に %JAVA_HOME%\bin を追加
  * Path を選んで「編集」→「新規」→ %JAVA_HOME%\bin を追加

3. 反映を確認
コマンドプロンプトを開いて以下を実行：
```
java -version
javac -version
```
バージョン情報が表示されればOK。

## jabbaの場合
### jabbaのインストール
下記コマンドを実行
```
// 管理者権限でPowerShellを開いて実行する
// PowerShellでスクリプト実行の許可を与える
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

// jabbaのインストール
// 管理者ではないユーザーで実行する
iwr -useb https://github.com/shyiko/jabba/raw/master/install.ps1 | iex
```


# Mavenのインストール
## 公式ホームページからzipファイルを取得
下記リンク先から、apache-maven-3.9.10-bin.zipをダウンロード  
https://maven.apache.org/download.cgi

## zipファイルの展開
好きな場所（例：C:\Program Files\Apache\Maven）にzipファイルを展開  
展開後（C:\Program Files\Apache\Maven\apache-maven-3.9.10）

## 環境変数の設定
```
変数名：MAVEN_HOME
変数値：展開先のパス（C:\Program Files\Apache\Maven\apache-maven-3.9.10）
```

## Pathの設定
```
// "\"となっている箇所は￥に置き換える
%MAVEN_HOME%\bin
```

## 最終確認
下記コマンドを実行し、Mavenのバージョンが表示されれば完了
```
mvn -v
```