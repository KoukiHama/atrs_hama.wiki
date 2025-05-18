## 1. はじめに

### 1.1 本書の目的

本書は、航空券予約システム「ATRS（Airline Ticket Reservation System）」を、Ubuntu 22.04 LTS 上にインストール・構築するための技術手順書である。ATRS は、NTT ソフトウェアイノベーションセンタが公開する Java Web アプリケーションであり、Spring Framework、MyBatis、PostgreSQL、Tomcat などのオープンソース技術を活用している。

本書の目的は、開発・検証環境において以下の工程を一貫して実行可能とすることである：

* 開発用ライブラリ・環境のセットアップ
* PostgreSQL のソースビルドによるインストール
* ATRS のソース取得および構成変更
* データベース初期化およびテストデータ投入
* WAR パッケージのビルドと Tomcat へのデプロイ
* 起動と動作確認

### 1.2 対応バージョン

| 項目         | バージョン例 / 備考                    |
| ---------- | ------------------------------ |
| OS         | Ubuntu 22.04 LTS               |
| Java       | OpenJDK 17（`openjdk-17-jdk`）   |
| Maven      | 3.8.6 以降                       |
| PostgreSQL | 15.x（ソースビルドによるインストール）          |
| Tomcat     | 10.1.x（APT またはネイティブインストール）     |
| ATRS       | 1.11.0.RELEASE（GitHub で配布）     |
| ブラウザ       | Google Chrome / Firefox / Edge |

> 本手順書の対象は Ubuntu/Linux 系であるが、Windows 環境でも Maven・Tomcat ベースであれば応用可能。

### 1.3 前提条件

本書の手順を円滑に実行するために、以下の条件を満たしていることを前提とする：

* **sudo 権限を持つユーザーで作業できること**
* **インターネット接続が可能であること**
* 以下の基本的スキルを有していること：

  * Linux シェル操作（`cd`, `ls`, `vim`, `sudo` 等）
  * Java および Maven を利用した Web アプリケーション開発経験
  * PostgreSQL の基本操作（DB 作成、ユーザー作成等）
  * Git によるソース管理の利用経験
* ファイアウォールやプロキシの制限が適切に管理されており、以下の外部サービスに接続可能であること：

  * Maven Central Repository（[https://repo.maven.apache.org/maven2/）](https://repo.maven.apache.org/maven2/）)


---

## 2. 前提環境構築

Ubuntu 22.04 上で ATRS を動作させるために必要なパッケージ・ミドルウェアを準備する。OSの更新、Java環境、Maven、Git、および Tomcat のセットアップに加えて、PostgreSQL をソースコードからビルドし、ATRS ソースを取得する。

---

### 2.1 OS 更新と共通ツール

まず、システムを最新化し、ビルド等に必要な基本ツールを導入する。

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y build-essential curl unzip wget
```

* `build-essential`: GCC、make 等の開発ツール群
* `curl`, `wget`: 外部スクリプトやソース取得に必要
* `unzip`: zip ファイル展開用

---

### 2.2 Java／Maven／Git インストール

ATRS は Java 17 を使用し、Maven によってビルドされる。Git はソース取得に利用。

```bash
sudo apt install -y openjdk-17-jdk maven git
```

#### バージョン確認

```bash
java -version      # → OpenJDK 17 が表示されること
mvn -version       # → Apache Maven 3.x 系が表示されること
git --version      # → Git のバージョンが表示されること
```

---

### 2.3 Tomcat10 インストール

#### Option A: apt パッケージで簡易インストール（推奨）

```bash
sudo apt install -y tomcat10
sudo systemctl enable --now tomcat10
```

#### 動作確認

```bash
systemctl status tomcat10
curl -I http://localhost:8080/   # → HTTP/1.1 200 OK が返れば成功
```

> ネイティブ版インストール手順は付録 B を参照。

---

## 2.4 PostgreSQL ソースからビルド＆設定

Ubuntu 標準パッケージの PostgreSQL を利用する代わりに、公式ソースコードから PostgreSQL をビルド・インストールし、systemd によりサービス起動できるように設定します。

### 2.4.1 ソースコード取得

以下のコマンドにより、最新版の PostgreSQL ソースを取得します（例では v15.4 を使用）。

```bash
cd /usr/local/src
sudo wget https://ftp.postgresql.org/pub/source/v15.4/postgresql-15.4.tar.gz
sudo tar -xvzf postgresql-15.4.tar.gz
cd postgresql-15.4
```

### 2.4.2 ビルド依存ツールの導入

PostgreSQL のビルドには以下の開発パッケージが必要です：

```bash
sudo apt update
sudo apt install -y build-essential libreadline-dev zlib1g-dev flex bison
```

### 2.4.3 PostgreSQL のコンパイル＆インストール

```bash
./configure --prefix=/opt/pgsql
make -j$(nproc)
sudo make install
```

インストール先は `/opt/pgsql` に指定しています。インストール後のディレクトリ構成は以下のようになります：

* 実行ファイル：`/opt/pgsql/bin`
* 設定ファイル／データ格納：`/opt/pgsql/data`（初期化で作成）

#### ユーザーとディレクトリ準備

```bash
sudo useradd -m -s /bin/bash postgres
sudo mkdir /opt/pgsql/data
sudo chown -R postgres:postgres /opt/pgsql
```

#### DB 初期化

```bash
sudo -u postgres /opt/pgsql/bin/initdb -D /opt/pgsql/data --encoding=UTF8 --locale=en_US.UTF-8
```

### 2.4.4 systemd サービス定義

以下の systemd ユニットファイルを作成してサービス管理を有効化します。

```bash
sudo tee /etc/systemd/system/postgresql-custom.service <<EOF
[Unit]
Description=PostgreSQL (custom build)
After=network.target

[Service]
Type=forking
User=postgres
Group=postgres
ExecStart=/opt/pgsql/bin/pg_ctl -D /opt/pgsql/data -l /opt/pgsql/data/logfile start
ExecStop=/opt/pgsql/bin/pg_ctl -D /opt/pgsql/data stop
ExecReload=/opt/pgsql/bin/pg_ctl -D /opt/pgsql/data reload
PIDFile=/opt/pgsql/data/postmaster.pid

[Install]
WantedBy=multi-user.target
EOF
```

サービス登録：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now postgresql-custom
```

### 2.4.5 サービス起動＆動作確認

```bash
sudo systemctl status postgresql-custom
```

`active (running)` が表示されていれば成功です。

パス設定（ログイン後に反映）：

```bash
echo 'export PATH=/opt/pgsql/bin:$PATH' | sudo tee -a /etc/profile.d/postgres.sh
source /etc/profile.d/postgres.sh
```

---


## 2.5 ATRS ソースコードの取得

ATRS（Airline Ticket Reservation System）は Macchinetta オンライン版を利用した Web アプリケーションであり、Maven によるマルチモジュール構成となっています。本手順では GitHub からソースコードを取得し、作業ディレクトリを整備します。

### 2.5.1 作業ディレクトリの準備

まずは、ATRS を配置するための作業ディレクトリを作成します。

```bash
cd ~
mkdir -p workspace/atrs
cd workspace/atrs
```

> このディレクトリ以下に、アプリケーションのソースやビルド成果物などを格納していきます。

---

### 2.5.2 Git リポジトリのクローン

公式リリース版を取得するため、指定のタグ（v1.11.0.RELEASE）を明示して `git clone` を実行します。

```bash
git clone --branch 1.11.0.RELEASE https://github.com/Macchinetta/atrs.git
cd atrs
```

* `--branch` により、指定されたバージョンのソースコードを直接チェックアウトできます。
* `cd atrs` により、クローンされたプロジェクトのルートディレクトリに移動します。

---

### 2.5.3 モジュール構成の確認

ATRS は以下のようなマルチモジュール構成で提供されています。各モジュールの役割は以下の通りです。

```bash
ls -1
# atrs/
# atrs-domain/
# atrs-env/
# atrs-initdb/
# atrs-web/
# pom.xml
```

| モジュール名        | 役割             |
| ------------- | -------------- |
| `atrs`        | 親プロジェクト（POM管理） |
| `atrs-domain` | ドメイン層（業務ロジック）  |
| `atrs-env`    | 環境依存の設定資材      |
| `atrs-initdb` | DB 初期化スクリプト    |
| `atrs-web`    | Web アプリケーション本体 |

---

### 2.5.4 Git 状態の確認（任意）

取得されたソースのブランチとコミットを記録しておくと、再現性の確保や変更検出時の確認に役立ちます。

```bash
git status       # On branch 1.11.0.RELEASE
git rev-parse HEAD  # → コミットハッシュ確認
```

---

### 2.5.5 Maven の初期動作確認（オプション）

以下コマンドでプロジェクト構成に問題がないか確認します。

```bash
mvn validate
```

成功すれば、依存関係が解決され、構成に大きな問題はないとみなせます。

---



## 3. データベース接続設定

本章では、PostgreSQL に ATRS 用データベースと接続ユーザーを作成し、アプリケーションが利用できるように接続設定を行う手順を示します。加えて、Spring の設定ファイルに接続情報を反映し、接続確認まで実施します。

### 3.1 ATRS 用データベース／ユーザー作成

#### 手順

1. PostgreSQL の対話モード `psql` にスーパーユーザーでログインします。

   ```bash
   sudo -u postgres psql -h /tmp
   ```

　　なお、PATHが通ってない場合は

   ```bash
   sudo -u postgres env "PATH=/opt/pgsql/bin:$PATH" psql -h /tmp
   ```

2. データベース `atrs` を UTF-8 で作成します。

   ```sql
   CREATE DATABASE atrs   WITH ENCODING = 'UTF8'
       LC_COLLATE = 'en_US.UTF-8'
       LC_CTYPE = 'en_US.UTF-8'
       TEMPLATE = template0;
   ```

3. 接続用ユーザー `atrs_user` を作成し、パスワードを設定します。

   ```sql
   CREATE USER atrs_user WITH PASSWORD 'atrs_pass';
   ```

4. 権限を付与します。

   ```sql
   GRANT ALL PRIVILEGES ON DATABASE atrs TO atrs_user;
   ```

5. `\q` で `psql` を終了します。

#### 注意事項

* `TEMPLATE template0` を指定することで、SQL\_ASCII などの非推奨ロケールを避け、必ず UTF-8 のデータベースを作成できます。
* このユーザーおよび DB はアプリケーションの `atrs-infra.properties` 設定と一致させる必要があります。

---

### 3.2 Spring 設定ファイル書き換え

ATRS アプリケーションは、Spring のプロパティファイルで DB 接続情報を指定します。以下のファイルを修正してください。

#### 対象ファイル

```
atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties
```

#### 修正内容（diff）

```diff
-database.url=jdbc:postgresql://127.0.0.1:5432/atrs
-database.username=postgres
-database.password=postgres
+database.url=jdbc:postgresql://127.0.0.1:5432/atrs
+database.username=atrs_user
+database.password=atrs_pass
```

* `url` の変更は不要。
* `username` と `password` のみ、前セクションで作成したものに置き換えてください。

#### 補足

このファイルの設定が `atrs-initdb` モジュールや Spring Boot 起動時に利用されるため、値の不一致により SQL スクリプトの適用やアプリ起動が失敗する可能性があります。

---

### 3.3 接続テスト

アプリケーションを動かす前に、設定したユーザーで接続確認を行いましょう。

```bash
psql -U atrs_user -d atrs -h localhost -W -c "\dt"
```

* パスワード入力が求められるので `atrs_pass` を入力。
* テーブルはまだ存在しないため一覧は空で構いませんが、エラーが出ないことを確認します。


---


## 4. アプリケーション設定変更

ATRS を PostgreSQL 環境で動作させるためには、アプリケーション内部の設定ファイルにおけるデータソース構成（JDBC URL、ユーザー名、パスワードなど）を実環境に合わせて変更する必要があります。

### 4.1 Spring プロパティ変更

ATRS は Spring Framework によって構成されており、データベース接続設定は `atrs-env` モジュール配下にあるプロパティファイルで管理されています。

#### 対象ファイル

```
atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties
```

#### 修正内容

```diff
--- atrs-infra.properties.orig
+++ atrs-infra.properties
@@
-database.url=jdbc:postgresql://127.0.0.1:5432/atrs
-database.username=postgres
-database.password=postgres
+database.url=jdbc:postgresql://127.0.0.1:5432/atrs
+database.username=atrs_user
+database.password=atrs_pass
```

* **database.url**：JDBC URL は PostgreSQL 用に既に正しく記述されているため変更不要です。
* **database.username / password**：第3章で作成した PostgreSQL ユーザーの認証情報に合わせて編集します。

#### 補足

* `database=POSTGRESQL` および `database.driverClassName=org.postgresql.Driver` の設定値も確認してください（通常は変更不要です）。
* 接続先ホスト名やポート番号がデフォルト (`localhost:5432`) 以外の場合は、合わせて修正してください。

---

### 4.2 Maven プロファイル確認

ATRS の初期データ投入や SQL スクリプト実行には、Maven のプロファイルを利用します。

#### 対象ファイル

```
atrs-initdb/pom.xml
```

#### 確認項目

以下のように、`integration-test-postgres` プロファイルが定義済みであることを確認します：

```xml
<profile>
  <id>integration-test-postgres</id>
  <properties>
    <database>POSTGRESQL</database>
    <database.driverClassName>org.postgresql.Driver</database.driverClassName>
    <database.url>jdbc:postgresql://127.0.0.1:5432/atrs</database.url>
    <database.username>atrs_user</database.username>
    <database.password>atrs_pass</database.password>
  </properties>
</profile>
```

この設定によって、SQL 実行時やビルド時に PostgreSQL が正しく使用されるようになります。


---


## 5. SQL スクリプト適用

ATRS では、Maven の `sql:execute` ゴールを用いて、PostgreSQL に対しスキーマと初期データを自動で投入します。本章ではその手順と、エラーが出た場合の対処法について解説します。

---

### 5.1 Maven でスキーマ＆テストデータ投入

#### 作業ディレクトリへ移動

```bash
cd ~/workspace/atrs/atrs-initdb
```

#### スクリプトの実行

PostgreSQL 用プロファイル（`integration-test-postgres`）を指定し、以下のコマンドを実行します。

```bash
mvn clean sql:execute -P integration-test-postgres 2>&1 | tee migrate.log
```

* `clean`: 以前のビルドキャッシュをクリアします。
* `sql:execute`: SQL ファイルを順番に実行します。
* `-P integration-test-postgres`: PostgreSQL に最適化されたプロファイルを使用します。

#### 正常完了の確認

ログに以下が表示されていれば成功です：

```
[INFO] BUILD SUCCESS
```

---

### 5.2 実行ログ確認＆エラー対処

#### エラー検出

ログファイルに `[ERROR]` が含まれていないかをチェックします。

```bash
grep "\[ERROR\]" migrate.log
```

#### よくあるエラーとその対処

| エラー種別     | 原因                          | 対処法                                      |
| --------- | --------------------------- | ---------------------------------------- |
| 外部キー制約違反  | テーブル作成や削除順の不備               | テーブルの依存順序を修正するか、SQL を DROP CASCADE に書き換え |
| 重複キー      | テストデータが既に投入されている            | `mvn clean` を事前に実行、または対象データを削除して再実行      |
| SQL 文法エラー | PostgreSQL 特有の構文ミスやシーケンス未定義 | `*.sql` ファイルの記述を見直し修正                    |

#### Proxy 環境下の注意

企業ネットワークなど Proxy 環境下では、Maven の `settings.xml` に Proxy 設定が必要です：

```xml
<proxies>
  <proxy>
    <id>example-proxy</id>
    <active>true</active>
    <protocol>http</protocol>
    <host>proxy.example.com</host>
    <port>8080</port>
  </proxy>
</proxies>
```

---

### 5.3 テーブル一覧／件数チェック

スクリプト実行後、psql でテーブルが正しく作成され、データが投入されたことを確認します。

```bash
sudo -u postgres psql -d atrs -c "\dt"
sudo -u postgres psql -d atrs -c "SELECT COUNT(*) FROM MEMBER;"
sudo -u postgres psql -d atrs -c "SELECT COUNT(*) FROM FLIGHT;"
```

#### テストデータの内容（補足）

* `00240_insert_peak_time.sql` では、**現在年＋2年分のピーク時期データ**を投入します。
* `00250_insert_flight.sql` では、**システム日付から120日分のフライト情報**を投入します。

##### データ期間を変更したい場合：

* `00240_insert_peak_time.sql`:

  ```sql
  addingYear INT := 2;  -- この値を必要な年数に変更
  ```

* `00250_insert_flight.sql`:

  ```sql
  endDate DATE := current_date + 120;  -- この日数を変更
  ```

---

以下に、**6章・7章の修正版**を記載します。Tomcat の `read-only` 問題（`/atrs` 直書き）を解決するため、`report.dir` の変更とそれに伴うディレクトリ準備手順を反映済みです。

---
了解しました。以下に、\*\*修正済みの第6章「アプリケーションビルド」\*\*を提示します。
ポイントは、`report.dir` の修正を **ビルド前に必ず行う** という手順を明示した点です。

---

## 6. アプリケーションビルド

ATRS アプリケーションは、Maven によってマルチモジュール構成でビルドされ、最終的に `atrs-web` モジュールから `.war` ファイルが生成されます。
この章では、ビルド前の設定変更から WAR ファイル生成までの手順をまとめます。

---

### 6.0 ビルド前のプロパティ修正（重要）

ATRS は帳票出力の際に `report.dir` プロパティで指定されたパスにファイルを書き出そうとします。
デフォルトでは `/atrs/...` という **書き込みできないシステム直下**になっているため、Tomcat ユーザーが書き込めるディレクトリに変更する必要があります。

#### 対象ファイル

```
atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties
```

#### 修正内容

```diff
-report.dir=/atrs/reports/reservation
+report.dir=/var/lib/tomcat10/atrs-reports/reservation
```

> 修正を反映した状態でビルドしないと、WAR 内に古いプロパティが残り、起動時に `java.nio.file.FileSystemException: /atrs: Read-only file system` となります。

---

### 6.1 Maven クリーンビルド

#### 実行手順

```bash
# プロジェクトルートに移動
cd ~/workspace/atrs/atrs

# クリーンビルド（テストスキップ）
mvn clean package -DskipTests
```

#### コマンド説明

* `clean`: 以前のビルド成果物（target ディレクトリなど）を削除
* `package`: コンパイルと WAR パッケージングを実行
* `-DskipTests`: 単体テストをスキップして高速化

#### 注意事項

* 初回ビルド時は Maven による依存ライブラリのダウンロードに時間を要します（`~/.m2/repository` へキャッシュ）。
* `.properties` や `.xml` の変更はビルドし直さないと WAR に反映されません。

---

### 6.2 成果物（WAR）確認

ビルド完了後、WAR ファイルが以下に出力されます。

#### 確認コマンド

```bash
ls atrs-web/target/
```

#### 正常な出力例

```
atrs.war
```

この `atrs.war` ファイルを次章で Tomcat の `webapps/` 配下に配置します。


---

## 7. Tomcat へのデプロイ

この章では、Maven ビルドによって生成された `atrs.war` を Tomcat にデプロイし、アプリケーションを起動させるまでの手順を説明します。

---

### 7.1 レポート出力ディレクトリ準備（report.dir の対応）

ATRS アプリケーションは、帳票（予約履歴など）を出力するために起動時に `report.dir` で指定されたディレクトリにアクセスします。

`atrs-infra.properties` で以下のように変更している場合：

```properties
report.dir=/var/lib/tomcat10/atrs-reports/reservation
```

そのディレクトリを事前に作成し、Tomcat 実行ユーザーに書き込み権限を付与する必要があります。

#### 実行コマンド（apt 版 Tomcat10 の場合）

```bash
sudo mkdir -p /var/lib/tomcat10/atrs-reports/reservation
sudo chown -R tomcat:tomcat /var/lib/tomcat10/atrs-reports
```

> `/atrs` のような直下パスでは read-only filesystem によりエラーが発生します（FileSystemException など）。
> 書き込み可能な Tomcat 標準ディレクトリ配下を使用するのが安全です。

---

### 7.2 WAR の配置

Maven ビルド後、`atrs-web/target/atrs.war` に生成された WAR を Tomcat の `webapps/` に配置します。

#### デプロイ手順

```bash
# 1. Tomcat を停止
sudo systemctl stop tomcat10

# 2. 旧アプリケーション（WAR および展開済ディレクトリ）を削除
sudo rm -rf /var/lib/tomcat10/webapps/atrs*

# 3. WAR ファイルを配置
sudo cp ~/workspace/atrs/atrs-web/target/atrs.war /var/lib/tomcat10/webapps/atrs.war

# 4. Tomcat を起動
sudo systemctl start tomcat10
```

> WAR ファイルのファイル名は必ず `atrs.war` にリネームしてください（`atrs-web-1.11.0.RELEASE.war` のままでは `atrs-web` というコンテキストで展開されてしまいます）。

---

### 7.3 起動確認

#### サービスステータス確認

```bash
sudo systemctl status tomcat10
```

`active (running)` と表示されていれば起動は成功です。

---

#### ログ監視（リアルタイム）

```bash
sudo journalctl -u tomcat10 -f
```

または

```bash
sudo tail -n 100 /var/log/tomcat10/catalina.out
```

**チェックポイント：**

* `ServletRegistrationBean` のような Spring Boot の起動ログが出ている
* `Exception` や `Caused by:`、`FileSystemException` が出ていない
* `Context [/atrs] startup failed` が表示されていないこと


---

## 8. 動作確認・テスト

この章では、Tomcat へデプロイした ATRS アプリケーションが正しく起動しており、基本的な機能が問題なく動作するかを確認します。ブラウザを使用したアクセス検証、データベースのレコードチェック、ログ出力の確認までを含めます。

---

### 8.1 ブラウザ操作テスト

ATRS アプリケーションにアクセスし、画面表示と主要な操作フローが機能しているかを確認します。

#### 操作手順

1. ブラウザを起動して以下の URL にアクセスします：

   ```
   http://<ホスト名またはIPアドレス>:8080/atrs/
   ```

2. トップページが表示されることを確認します。

3. 以下の基本機能を一通り試行し、動作を確認してください：

| No. | 操作            | 確認ポイント             |
| --- | ------------- | ------------------ |
| 1   | 会員登録          | 登録完了メッセージが表示される    |
| 2   | ログイン          | 画面右上に会員名が表示される     |
| 3   | 空席照会          | 条件に応じた検索結果が一覧表示される |
| 4   | フライト選択 → 予約確定 | 「予約が完了しました」と表示される  |
| 5   | マイページ         | 自分の予約一覧が正しく表示される   |

> 初期データとしてログイン可能な会員情報（例：電電 太郎など）も用意されており、ユーザー名・パスワードは `0000000002 / aaaaa11111` などです。

---

### 8.2 DB データチェック

アプリ操作により正しくデータベースへ書き込みが行われたか、以下のように `psql` コマンド等で確認します。

#### 会員情報確認

```bash
sudo -u postgres psql -d atrs -c \
  "SELECT customer_no, kanji_family_name FROM MEMBER ORDER BY customer_no DESC LIMIT 1;"
```

#### 予約情報確認

直前の会員番号を使って以下を実行：

```bash
sudo -u postgres psql -d atrs -c \
  "SELECT * FROM RESERVATION WHERE customer_no = '<上記で確認した顧客No>';"
```

> また、フライト情報や空席数などが適切に記録されているか、`RESERVE_FLIGHT` テーブル等も併せて確認するのが望ましいです。

---

### 8.3 ログ最終確認

Tomcat および PostgreSQL のログをチェックし、起動エラーや例外が発生していないことを確認します。

#### Tomcat ログ確認

```bash
# catalina.out の例外検出
sudo grep -i exception /var/log/tomcat10/catalina.out
```

#### PostgreSQL ログ確認

```bash
# PostgreSQL エラーログの確認（バージョンに応じてパスを変更）
sudo grep -i error /var/log/postgresql/postgresql-15-main.log
```

> 上記ログに SEVERE や ERROR が出力されていないことが、正常稼働の判断材料になります。

---


# 9. 動作確認・テスト

ATRS の WAR 配置・Tomcat 起動が完了したら、Web ブラウザと PostgreSQL を用いて動作確認を行います。ここでは、UI レベルでの基本機能確認、DB 内容の整合性チェック、ログファイルの最終確認を行い、アプリケーションが正しく起動・動作しているかを確認します。

---

## 9.1 ブラウザ操作テスト

### 9.1.1 トップページアクセス確認

Tomcat 起動後、ブラウザを開き以下の URL にアクセスします：

```
http://<サーバーIP>:8080/atrs/
```

* 正常にトップページが表示されれば OK。
* 表示されない場合、Tomcat ログ（後述）を確認してください。

### 9.1.2 基本的な操作フロー確認

以下のテスト項目に従い、画面遷移や動作を確認します。

| No. | 操作            | 期待結果                 |
| --- | ------------- | -------------------- |
| 1   | 会員登録          | 会員登録完了メッセージが表示される    |
| 2   | ログイン          | ヘッダーにログインユーザー名が表示される |
| 3   | 空席照会          | 該当条件のフライト一覧が表示される    |
| 4   | フライト選択 → 予約確定 | 「予約が完了しました」が表示される    |
| 5   | マイページ確認       | 会員が保有する予約一覧が表示される    |

### 9.1.3 注意事項

* 初期登録済会員（例：0000000001 / aaaaa11111）を使用するとすぐにログイン確認が可能。
* 会員未登録の場合は、先に「会員登録」ボタンから登録しておく。

---

## 9.2 DB データチェック

アプリケーションの操作結果が DB に正しく反映されているか確認します。

### 9.2.1 登録済み会員情報の確認

```bash
sudo -u postgres psql -d atrs -c \
"SELECT customer_no, kanji_family_name FROM MEMBER ORDER BY customer_no DESC LIMIT 1;"
```

* 最新の登録済会員情報が表示されれば OK。

### 9.2.2 予約情報の確認

上記で取得した `customer_no` を使って予約情報を確認：

```bash
sudo -u postgres psql -d atrs -c \
"SELECT * FROM RESERVATION WHERE customer_no = '<顧客No>';"
```

さらに、紐づくフライト情報も確認：

```bash
sudo -u postgres psql -d atrs -c \
"SELECT * FROM RESERVE_FLIGHT WHERE reserve_id IN (SELECT reserve_id FROM RESERVATION WHERE customer_no = '<顧客No>');"
```

* `RESERVATION`, `RESERVE_FLIGHT` 両テーブルに期待通りのデータが入っていれば成功。

---

## 9.3 ログ最終確認

Tomcat および PostgreSQL のログに致命的エラーが出ていないかを確認します。

### 9.3.1 Tomcat ログ

```bash
sudo grep -i exception /var/log/tomcat10/catalina.out
```

* 異常終了、FileSystemException などが出ていないか確認。

### 9.3.2 PostgreSQL ログ

```bash
sudo grep -i error /var/log/postgresql/postgresql-15-main.log
```

* SQL 構文エラーやアクセス権エラーなどが出ていないか確認。

---

## 付録A. apt パッケージによる PostgreSQL インストール

この付録では、PostgreSQL をソースからビルドせず、APT パッケージ管理システムを用いて簡易にインストールする方法を紹介します。あくまで開発・検証向けの簡易手順であり、本手順書本編（2.4章）のソースビルド版とは排他です。

### A.1 apt でのインストール

以下の手順で PostgreSQL 14 以上をインストールします。

```bash
sudo apt update
sudo apt install -y postgresql postgresql-client
```

* `postgresql`：PostgreSQL サーバ本体
* `postgresql-client`：psql CLI などクライアント用ツール

APT パッケージはデフォルトで最新版（Ubuntu 22.04 では PostgreSQL 14.x〜15.x）が導入されます。

---

### A.2 サービス起動＆確認

#### サービス起動

```bash
sudo systemctl enable --now postgresql
```

* `--now` で即時起動
* `enable` により再起動後も自動起動

#### ステータス確認

```bash
sudo systemctl status postgresql
```

出力例：

```
● postgresql.service - PostgreSQL RDBMS
   Loaded: loaded (/lib/systemd/system/postgresql.service; enabled)
   Active: active (exited)
```

PostgreSQL は `active (exited)` 状態が正常です。これは親プロセスが各バージョン別の子プロセスに制御を委ねているためです。

---

### 注意事項

* 本手順でインストールされた PostgreSQL の設定ファイルは `/etc/postgresql/<ver>/main/` に配置されます。
* ログファイルは通常 `/var/log/postgresql/postgresql-<ver>-main.log` に出力されます。
* 本編で記載している PostgreSQL のビルドインストール（2.4章）とはディレクトリ構成やバージョン管理の仕組みが異なるため、併用は避けてください。

---


## 付録B. Tomcat ネイティブインストール（バイナリ配布版）

本編では `apt` による Tomcat10 の導入を基本としていますが、ここでは公式サイトからバイナリを取得して `/opt/tomcat` に直接配置する方法を紹介します。

**メリット**：

* 最新バージョンの Tomcat を柔軟に導入できる
* `apt` に依存しないシンプルな構成
* 起動構成やオプションを細かく調整可能

---

### B.1 tomcat 用ユーザー／グループの作成

```bash
sudo groupadd tomcat || true
sudo useradd -r -g tomcat -s /bin/false tomcat
```

* `-r`：システムユーザー
* `-s /bin/false`：ログイン不可ユーザー

---

### B.2 ディレクトリ作成

```bash
sudo mkdir -p /opt/tomcat
sudo chown tomcat:tomcat /opt/tomcat
```

---

### B.3 Tomcat バイナリのダウンロード

以下の例では Tomcat 10.1.16 を使用（最新版は[公式ダウンロードページ](https://tomcat.apache.org/download-10.cgi)で確認）。

```bash
cd /tmp
wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.16/bin/apache-tomcat-10.1.16.tar.gz
```

---

### B.4 展開・配置

```bash
sudo tar zxvf apache-tomcat-10.1.16.tar.gz -C /opt/tomcat --strip-components=1
sudo chown -R tomcat:tomcat /opt/tomcat
```

---

### B.5 systemd ユニットファイルの作成

```bash
cat << 'EOF' | sudo tee /etc/systemd/system/tomcat.service
[Unit]
Description=Apache Tomcat Web Application Server
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat

Environment="JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64"
Environment="CATALINA_PID=/opt/tomcat/temp/tomcat.pid"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_BASE=/opt/tomcat"
Environment="CATALINA_OPTS=-Xms512M -Xmx1024M"
Environment="JAVA_OPTS=-Djava.security.egd=file:///dev/urandom"

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

[Install]
WantedBy=multi-user.target
EOF
```

※ `JAVA_HOME` は使用している JDK に応じて調整してください。

---

### B.6 サービス登録＆起動

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now tomcat
```

---

### B.7 動作確認

```bash
sudo systemctl status tomcat
curl -I http://localhost:8080/
```

* `active (running)` が表示され、HTTP 200 OK が返れば正常起動です。

---

