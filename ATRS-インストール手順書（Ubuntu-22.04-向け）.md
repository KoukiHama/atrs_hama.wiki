## 第1章 はじめに

### 1.1 本書の目的

本書は、航空券予約システム「ATRS（Airline Ticket Reservation System）」を、**Ubuntu 22.04 LTS 環境上に構築・起動するための手順書**です。
ATRS は教育・学習用途の Web アプリケーションであり、以下のモダンな技術スタックを採用しています：

* Spring Framework 6.x（Servlet 6.0）
* PostgreSQL（ソースビルド版）
* Apache Tomcat 10（バイナリ版）
* Java 17/21（Jakarta EE 10 対応）

本手順書の目的は、次のような開発者・検証者が **ソースコードから WAR ファイルをビルドし、Tomcat 上で ATRS を正常動作させるまでの一連の手順**を確実に実行できるようにすることです。

### 1.2 カバーする内容

以下の工程について、設定ファイルやログ、トラブル例を交えながら丁寧に解説しています：

第1章の「1.2 カバーする内容」の末尾に、開発用の簡易起動を第6章で扱う旨を追記するのが自然です。たとえば以下のように追加してみてください。

---

### 1.2 カバーする内容

以下の工程について、設定ファイルやログ、トラブル例を交えながら解説しています：

* Ubuntu 環境への Java 21 / Maven / Git 等の導入
* PostgreSQL 15.x のソースビルドと systemd 化
* ATRS ソースコードの取得（GitHub）と初期構成の確認
* 接続用データベース・ユーザー作成および設定ファイル編集
* SQL スクリプトを用いたスキーマ・初期データの投入
* WAR ファイルのビルドと Tomcat 10 バイナリ版へのデプロイ
* `report.dir`（帳票出力ディレクトリ）の安全な設定と運用
* Tomcat 起動後の動作確認とトラブルシュート
* 開発用に Maven Cargo プラグインを使った組み込みTomcat起動手順（第6章で解説）

---


### 1.3 対応環境（構成バージョン）

| 項目         | バージョン例 / 備考                                                          |
| ---------- | -------------------------------------------------------------------- |
| OS         | Ubuntu 22.04 LTS                                                     |
| Java       | OpenJDK 21.0.7（`openjdk-21-jdk`）                                     |
| Maven      | 3.8.6 以上                                                             |
| PostgreSQL | 15.x（公式ソースビルド）                                                       |
| Tomcat     | 10.1.x（バイナリ版を /opt/tomcat に展開）                                       |
| ATRS       | 1.11.0.RELEASE（GitHub より取得）                                          |
| Spring     | 6.2.x（WAR 内の依存ライブラリで確認）                                              |
| WAR 配置先    | `/opt/tomcat/webapps/atrs.war`                                       |
| 帳票出力先      | `/opt/tomcat/var/reports/reservation`（システムプロパティまたは .properties にて設定） |

> ATRS は Jakarta EE 10（Servlet 6.0）に準拠するため、**Tomcat 9 以前では動作しません**。必ず Tomcat 10.1 系を使用してください。

### 1.4 対象読者と前提条件

本書は、以下のような環境で開発・検証作業を行う技術者を想定しています。

#### 対象読者の技術スキル

* Linux の CLI 操作に習熟している（`cd`, `vim`, `sudo`, `systemctl` など）
* Java / Maven プロジェクトのビルド経験がある
* Git を用いたソース取得およびバージョン管理ができる
* PostgreSQL におけるユーザー作成・SQL 実行等の基礎操作ができる

#### 作業環境の前提

* Ubuntu 22.04 に `sudo` 権限があるユーザーで作業可能
* インターネット接続があり、GitHub / Maven Central にアクセス可能
* ファイアウォールやプロキシ制限が適切に管理されている

#### 注意事項

* **帳票出力機能を利用する場合**、アプリケーションはデフォルトで `/atrs/...` にファイルを出力しようとしますが、このディレクトリは Ubuntu システムでは通常書き込み禁止です。`atrs-infra.properties` または Java 起動オプション `-Dreport.dir=...` により **安全なパスに変更**してください。
* 企業ネットワークやプロキシ下では、Maven の `settings.xml` にプロキシ設定を追加する必要があります（付録参照）。

---

この 1 章は、以降の環境構築・設定・ビルド・デプロイ手順に向けた前提の共有と、読者が想定される環境・目的に対して本書が整合していることを明示しています。



---

## 第2章：前提環境構築

本章では、ATRS アプリケーションを Ubuntu 22.04 LTS 上で構築・実行するために必要な開発環境を整えます。

---

### 2.1 システム更新と共通ツールの導入

Ubuntu のパッケージを最新化し、開発に必要なユーティリティをインストールします。

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential curl wget unzip vim git tar
```

| パッケージ名            | 用途                          |
| ----------------- | --------------------------- |
| `build-essential` | C/C++ ビルドツール一式（gcc, make 等） |
| `curl` / `wget`   | 外部ファイル取得ツール                 |
| `unzip`           | zip アーカイブ展開用                |
| `git`             | ソース管理・取得用                   |
| `vim`             | テキスト編集（任意のエディタでも可）          |
| `tar`             | アーカイブ展開用（Tomcat 配布物）        |

---

### 2.2 OpenJDK 21.0.7 のインストール

ATRS は Spring Framework 6.x に依存しており、**Java 17 以上**が必須です。本手順では最新の LTS である **OpenJDK 21.0.7** を使用します。

#### インストール

```bash
sudo apt install -y openjdk-21-jdk
```

#### バージョン確認

```bash
java -version
```

出力例：

```
openjdk version "21.0.7" 2025-04-16
OpenJDK Runtime Environment (build 21.0.7+6-Ubuntu-0ubuntu124.04)
```

---

### 2.3 Maven のインストール

ATRS プロジェクトは Maven によるマルチモジュール構成のため、ビルドツールとして Maven を導入します。

```bash
sudo apt install -y maven
```

#### バージョン確認

```bash
mvn -version
```

出力例：

```
Apache Maven 3.8.6
Java version: 21.0.7
```

> Maven 3.8.6 以上であることを確認してください。

---

### 2.4 Git のインストール（ソース取得用）

GitHub から ATRS ソースコードを取得するため、Git をインストールします。

```bash
sudo apt install -y git
```

#### バージョン確認

```bash
git --version
```

出力例：

```
git version 2.34.1
```

---

### 2.5 Tomcat 10 のバイナリインストール（公式サイトより取得）

ATRS 1.11.0 は Jakarta EE 10（Servlet 6.0）ベースであり、**Tomcat 10.1.x 系**が必要です。APT では対応バージョンが古いため、公式バイナリからインストールします。

#### 2.5.1 ユーザーとディレクトリの準備

```bash
sudo useradd -r -m -U -d /opt/tomcat -s /bin/false tomcat
```

```bash
sudo mkdir -p /opt/tomcat
```

#### 2.5.2 Tomcat バイナリの取得と展開

以下ではバージョン `10.1.16` を例としています（最新版は[公式サイト](https://tomcat.apache.org/download-10.cgi)を参照）。

```bash
cd /tmp
wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.16/bin/apache-tomcat-10.1.16.tar.gz
sudo tar -xvzf apache-tomcat-10.1.16.tar.gz -C /opt/tomcat --strip-components=1
sudo chown -R tomcat:tomcat /opt/tomcat
```

---

#### 2.5.3 systemd による Tomcat サービス登録

```bash
sudo tee /etc/systemd/system/tomcat.service > /dev/null <<EOF
[Unit]
Description=Apache Tomcat Web Application Server
After=network.target

[Service]
Type=forking

User=tomcat
Group=tomcat

Environment="JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64"
Environment="CATALINA_PID=/opt/tomcat/temp/tomcat.pid"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_BASE=/opt/tomcat"
Environment="CATALINA_OPTS=-Xms512M -Xmx1024M"
Environment="JAVA_OPTS=-Djava.io.tmpdir=/home/kouki/tomcat-temp"

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

[Install]
WantedBy=multi-user.target
EOF
```

#### サービス有効化＆起動

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now tomcat
```

#### 動作確認

```bash
sudo systemctl status tomcat
```

もしくは

```bash
curl -I http://localhost:8080/
```

→ `HTTP/1.1 200 OK` が返れば正常。

---

## 2.6 PostgreSQL のインストール準備

この環境では PostgreSQL を **ソースビルド** で導入します（APT を使う場合は付録参照）。

#### 必要なビルド依存ライブラリの導入：

```bash
sudo apt install -y libreadline-dev zlib1g-dev flex bison
```

#### ソースコード取得（例：v15.4）

```bash
cd /usr/local/src
sudo wget https://ftp.postgresql.org/pub/source/v15.4/postgresql-15.4.tar.gz
sudo tar -xvzf postgresql-15.4.tar.gz
cd postgresql-15.4
```


---

## 2.7 PostgreSQL の構築（ソースビルド）

ATRS の検証において PostgreSQL は重要なミドルウェアであり、ソースビルドによりバージョンを厳密に指定しつつ、最小構成で導入することが可能です。

---

### 2.7.1 ビルド依存パッケージの導入

```bash
sudo apt update
sudo apt install -y libreadline-dev zlib1g-dev flex bison
```

---

### 2.7.2 ソース取得と展開

以下の例では PostgreSQL 15.4 を利用します。

```bash
cd /usr/local/src
sudo wget https://ftp.postgresql.org/pub/source/v15.4/postgresql-15.4.tar.gz
sudo tar -xvzf postgresql-15.4.tar.gz
cd postgresql-15.4
```

---

### 2.7.3 ビルドとインストール

PostgreSQL を `/opt/pgsql` にインストールします。

```bash
./configure --prefix=/opt/pgsql
make -j$(nproc)
sudo make install
```

> `--prefix=/opt/pgsql` はインストール先を指定しています。

---

### 2.7.4 PostgreSQL ユーザーとディレクトリ作成

```bash
sudo useradd -m -s /bin/bash postgres
sudo mkdir -p /opt/pgsql/data
sudo chown -R postgres:postgres /opt/pgsql
```

---

### 2.7.5 DB クラスタ初期化

```bash
sudo -u postgres /opt/pgsql/bin/initdb -D /opt/pgsql/data \
  --encoding=UTF8 --locale=en_US.UTF-8
```

> `--locale` を指定することで文字コード・照合順序の不整合を防ぎます。

---

### 2.7.6 環境変数の永続化

PostgreSQL のバイナリが `PATH` に入るよう設定します。

```bash
echo 'export PATH=/opt/pgsql/bin:$PATH' | sudo tee /etc/profile.d/pgsql.sh
source /etc/profile.d/pgsql.sh
```

---

### 2.7.7 systemd ユニットの定義

```bash
sudo tee /etc/systemd/system/postgresql-custom.service > /dev/null <<EOF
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

---

### 2.7.8 サービス登録と起動

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now postgresql-custom
```

---

### 2.7.9 動作確認

```bash
sudo systemctl status postgresql-custom
```

`active (running)` であれば起動成功です。

---

### 2.7.10 psql 接続確認

```bash
sudo -u postgres /opt/pgsql/bin/psql -h /tmp
```

または `PATH` 設定済みであれば：

```bash
sudo -u postgres psql -h /tmp
```

---

### 2.7.11 補足：ロケール・エンコーディング

初期化オプション `--encoding=UTF8 --locale=en_US.UTF-8` を指定することで、後続のデータベースが UTF-8 かつ ANSI な照合順序で動作するようになります。これは ATRS のテーブル設計や SQL 実行において **全角・半角・記号等の文字列処理で重要**です。

---



## 2.8 ATRS ソースコードの取得と初期構成

本節では、ATRS（Airline Ticket Reservation System）のソースコードを GitHub リポジトリから取得し、ローカル開発環境に適切に配置する手順を示します。
このプロジェクトは Maven ベースのマルチモジュール構成であり、取得直後にディレクトリ構造やバージョンを確認しておくことが望ましいです。

---

### 2.8.1 作業ディレクトリの作成

以下のように任意のワークスペースを作成し、そこに移動します。

```bash
cd ~
mkdir -p workspace/atrs
cd workspace/atrs
```

> `~/workspace/atrs` 以下に全てのソースコードとビルド成果物が配置される想定です。

---

### 2.8.2 ソースコードのクローン

Macchinetta が GitHub 上に公開している ATRS の公式リリースをクローンします。

```bash
git clone --branch 1.11.0.RELEASE https://github.com/Macchinetta/atrs.git
cd atrs
```

#### 解説：

* `--branch 1.11.0.RELEASE` により、明示的に安定版を取得
* `atrs` ディレクトリが作成され、その中に Maven プロジェクトが展開されます

---

### 2.8.3 プロジェクト構成の確認

ATRS は以下のようなマルチモジュール構成です。

```bash
ls -1
```

```text
atrs
atrs-domain
atrs-env
atrs-initdb
atrs-web
pom.xml
```

| モジュール名        | 説明                   |
| ------------- | -------------------- |
| `atrs`        | 親モジュール（pom.xml の親）   |
| `atrs-domain` | 業務ロジック層（サービス、モデル）    |
| `atrs-env`    | 環境依存設定（DB 接続など）      |
| `atrs-initdb` | データベース初期化スクリプト（SQL）  |
| `atrs-web`    | Web アプリケーション（最終 WAR） |

---

### 2.8.4 Git 状態の確認（任意）

取得直後の状態を記録しておくことで、将来的な差分確認やトラブル時のロールバックに役立ちます。

```bash
git status
git log -n 1
git rev-parse HEAD
```

---

### 2.8.5 Maven の初期構成確認

Maven の設定と依存解決が正しく行えるか確認するため、初回は `validate` ゴールを実行します。

```bash
mvn validate
```

成功すれば、依存解決やプロジェクト構成に大きな問題はありません。

---

### 2.8.6 補足：`.m2` のプロキシ対応（必要時）

プロキシ環境下では Maven の `~/.m2/settings.xml` に以下のようなプロキシ設定を記述する必要があります。

```xml
<settings>
  <proxies>
    <proxy>
      <id>example-proxy</id>
      <active>true</active>
      <protocol>http</protocol>
      <host>proxy.example.com</host>
      <port>8080</port>
    </proxy>
  </proxies>
</settings>
```

---


## 2.9 PostgreSQL 接続設定

ATRS アプリケーションでは、PostgreSQL データベースに対する接続設定をプロパティファイルで定義しており、アプリケーション起動時や初期データ投入時に利用されます。本節では、アプリケーションで使用する **データベースとユーザーの作成** および **接続プロパティの反映** を行います。

---

### 2.9.1 データベースとユーザーの作成

まずは PostgreSQL 側で、ATRS 用のデータベースと専用ユーザーを作成します。

#### 手順

```bash
# PostgreSQL の psql にスーパーユーザーで接続
sudo -u postgres psql -h /tmp
```

もしくは、PATH が通っていない場合：

```bash
sudo -u postgres env "PATH=/opt/pgsql/bin:$PATH" psql -h /tmp
```

次に、SQL を用いてデータベースとユーザーを作成：

```sql
-- データベース作成
CREATE DATABASE atrs
  WITH ENCODING = 'UTF8'
       LC_COLLATE = 'en_US.UTF-8'
       LC_CTYPE = 'en_US.UTF-8'
       TEMPLATE = template0;

-- ユーザー作成（任意のパスワードを指定）
CREATE USER atrs_user WITH PASSWORD 'atrs_pass';

-- 権限付与
GRANT ALL PRIVILEGES ON DATABASE atrs TO atrs_user;

\q  -- psql 終了
```

#### 注意点

* `TEMPLATE template0` により UTF-8 が確実に適用されます。
* 本手順で作成したユーザー／パスワードを、後続のプロパティ設定で利用します。

---

### 2.9.2 Spring 設定ファイルの編集

ATRS アプリケーションは Spring Framework をベースとしており、DB 接続設定は外部プロパティファイル（`atrs-infra.properties`）に定義されています。

#### 対象ファイル

```
atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties
```

#### 修正内容（デフォルト→修正）

```diff
-database.username=postgres
-database.password=postgres
+database.username=atrs_user
+database.password=atrs_pass
```

> `database.url` は通常そのままで構いません（`jdbc:postgresql://127.0.0.1:5432/atrs`）。

---

### 2.9.3 Maven プロファイルの確認（initdb 用）

`atrs-initdb` モジュールにて、初期データ投入用のプロファイルが定義されています。
PostgreSQL 環境で使用するプロファイル `integration-test-postgres` を次章以降で利用します。

#### 対象ファイル

```
atrs-initdb/pom.xml
```

#### 該当プロファイルの一部（抜粋）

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

#### 確認ポイント

* `url`, `username`, `password` が前節の設定と一致していること。
* 変更した場合は `pom.xml` のプロファイル定義も編集してください。

---

### 2.9.4 psql による接続確認（任意）

作成したユーザーが正常に接続できるか確認します。

```bash
psql -U atrs_user -d atrs -h localhost -W -c "\dt"
```

* パスワード入力が求められます（`atrs_pass`）。
* テーブルはまだ存在しなくても OK。エラーが出ないことを確認。

---


## 2.10 SQL スクリプトの適用（初期データ投入）

ATRS プロジェクトには、PostgreSQL に対応したスキーマ定義およびテストデータが同梱されており、Maven のプラグイン機能を用いて自動で適用できます。
ここでは、`atrs-initdb` モジュール配下にある SQL スクリプトを PostgreSQL に適用する方法を説明します。

---

### 2.10.1 使用モジュールとプロファイル

* 使用モジュール：`atrs-initdb`
* Maven プロファイル：`integration-test-postgres`

このプロファイルは、PostgreSQL 用の JDBC 接続情報と、使用する SQL スクリプトのパスを Maven に提供します。

---

### 2.10.2 実行手順

```bash
cd ~/workspace/atrs/atrs-initdb

# SQL スクリプトを PostgreSQL に適用
mvn clean sql:execute -P integration-test-postgres 2>&1 | tee migrate.log
```

#### 解説：

| コマンド                           | 説明                                        |
| ------------------------------ | ----------------------------------------- |
| `mvn clean`                    | 古いビルド結果を削除し、再構築を可能にする                     |
| `sql:execute`                  | SQL スクリプト（`src/main/resources/sql/`）を順次実行 |
| `-P integration-test-postgres` | PostgreSQL 向けの接続情報／スクリプトを指定               |
| `tee migrate.log`              | 実行ログを画面に表示しつつファイルに保存（エラー解析に有用）            |

---

### 2.10.3 成功確認

スクリプトが正常に完了すると、以下のように `BUILD SUCCESS` が表示されます：

```
[INFO] BUILD SUCCESS
```

ログの末尾を確認するには以下を実行します：

```bash
tail -n 20 migrate.log
```

---

### 2.10.4 エラー時の確認ポイント

```bash
grep "\[ERROR\]" migrate.log
```

#### よくあるエラーと対処法：

| エラー内容             | 原因                                      | 対処方法                                        |
| ----------------- | --------------------------------------- | ------------------------------------------- |
| 外部キー制約エラー         | テーブル作成／削除順序が誤っている                       | SQL ファイル順を見直す or DROP 文を CASCADE に変更        |
| 重複キー／データの再投入      | 同じ SQL を複数回実行している                       | `mvn clean` を忘れずに実行、または DB を一度削除して再作成       |
| `psql: FATAL` エラー | 接続ユーザー・パスワード・DB 名が不一致                   | `atrs-infra.properties` と `pom.xml` の設定を再確認 |
| シーケンスが存在しない       | SQL ファイルの適用順ミス or PostgreSQL 用でないファイル使用 | 使用 SQL が PostgreSQL 用であることを確認（方言違いに注意）      |

---

### 2.10.5 適用結果の確認（テーブル／データ）

```bash
# テーブル一覧表示
sudo -u postgres psql -d atrs -c "\dt"

# 件数確認（例：MEMBER テーブル）
sudo -u postgres psql -d atrs -c "SELECT COUNT(*) FROM MEMBER;"
```

---

### 2.10.6 データ投入期間の変更（任意）

初期データのスクリプトには、動的に期間を生成する処理（PL/pgSQL）が含まれています。

#### 対象ファイルの例：

* `00240_insert_peak_time.sql`
  → ピーク時間帯の年数追加（`addingYear := 2;` など）

* `00250_insert_flight.sql`
  → フライト情報の適用日数（`endDate := current_date + 120;`）

必要に応じて `src/main/resources/sql/` 配下のスクリプトを編集することで調整可能です。

---


## 第3章 アプリケーションのビルド

ATRS は Maven によるマルチモジュール構成で管理されており、最終的に `atrs-web` モジュールから WAR ファイルが生成されます。
この章では、ビルドに先立ち必要な設定変更（特にレポート出力ディレクトリ）を反映したうえで、`mvn package` による一括ビルドを行います。

---

### 3.1 プロパティ修正：`report.dir` の変更（重要）

ATRS アプリケーションは、帳票（予約履歴PDFなど）を出力するため、起動時に `report.dir` で指定されたパスに書き込みを行おうとします。

#### デフォルト状態の問題点：

```properties
report.dir=/atrs/reports/reservation
```

このパスは Linux システム直下に存在し、Tomcat 実行ユーザー（例：`tomcat`）が書き込むには root 権限が必要なため、\*\*起動失敗（AccessDeniedException）\*\*の原因になります。

---

#### 対処方法：安全なパスに変更

```properties
report.dir=/opt/tomcat/var/reports/reservation
```

#### 編集対象ファイル：

```bash
atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties
```

#### 修正例（diff）：

```diff
-report.dir=/atrs/reports/reservation
+report.dir=/opt/tomcat/var/reports/reservation
```

> **注意：** WAR を作成する前にこの修正を必ず行ってください。修正前にビルドした場合、アプリケーション起動時に `/atrs` への書き込み権限がなくエラーとなります。

---

### 3.2 Maven ビルドの実行

#### 手順：

```bash
cd ~/workspace/atrs/atrs

# クリーンビルド（テストはスキップ）
mvn clean package -DskipTests
```

#### 各オプションの意味：

| オプション         | 説明                           |
| ------------- | ---------------------------- |
| `clean`       | 以前のビルド成果物（target ディレクトリ等）を削除 |
| `package`     | `.class` のコンパイルと WAR の生成を行う  |
| `-DskipTests` | 単体テスト（JUnit 等）をスキップして高速化     |

---

### 3.3 WAR ファイルの確認

ビルドが完了すると、以下に `atrs.war` が生成されます。

```bash
ls atrs-web/target/
```

出力例：

```
atrs.war
classes/
maven-status/
...
```

生成された `atrs.war` を次章（第4章）で Tomcat にデプロイします。

---

### 3.4 よくあるビルドエラーと対処

| エラー内容                                         | 原因                                         | 対処方法                                        |
| --------------------------------------------- | ------------------------------------------ | ------------------------------------------- |
| `Cannot resolve symbol` 系                     | 必要な依存ライブラリの解決に失敗                           | `~/.m2/settings.xml` に Maven プロキシ設定を確認      |
| `Permission denied` や `Read-only file system` | `report.dir` の設定が `/atrs` など root 配下になっている | `report.dir` を `/opt/tomcat/...` 等に修正し、再ビルド |
| `OutOfMemoryError: Java heap space`           | ビルド時に Java ヒープサイズ不足                        | `MAVEN_OPTS="-Xmx1024m"` を設定してから `mvn` を実行  |

---

### 3.5 ビルドキャッシュの場所

Maven がダウンロードした依存ライブラリは以下に格納されます：

```bash
~/.m2/repository
```

* ネットワーク不調時でも再利用可能なため、通常は削除しないでください。

---



## 第4章 Tomcat へのデプロイと起動確認

本章では、ビルド済の ATRS アプリケーション（`atrs.war`）を Tomcat に配置し、Web アプリケーションとして動作させる手順を解説します。
帳票出力用のディレクトリに関する事前準備や、`setenv.sh` によるプロパティ指定方法も含めて、確実にアプリケーションが起動するよう設定を行います。

---

### 4.1 デプロイ準備：帳票出力ディレクトリの作成

ATRS は帳票生成機能を持ち、アプリケーション起動時に `report.dir` に設定されたパスに出力用フォルダを作成しようとします。
このパスが存在しない、または書き込み不可だと、以下のようなエラーで **起動に失敗**します：

```
java.nio.file.AccessDeniedException: /atrs
```

#### 推奨パスと作成手順（例）

```bash
sudo mkdir -p /opt/tomcat/var/reports/reservation
sudo chown -R tomcat:tomcat /opt/tomcat/var/reports
```

---

### 4.2 setenv.sh による `report.dir` の指定

ATRS では、プロパティファイル (`atrs-infra.properties`) の `report.dir` をハードコードせず、**Java システムプロパティで上書き**することで柔軟に運用可能です。

#### 手順：

1. `CATALINA_HOME/bin` に `setenv.sh` を作成（または編集）：

```bash
sudo nano /opt/tomcat/bin/setenv.sh
```

2. 以下の内容を追記：

```bash
#!/bin/bash
export CATALINA_OPTS="$CATALINA_OPTS -Dreport.dir=/opt/tomcat/var/reports/reservation"
```

> ファイルに実行権限が必要です：

```bash
sudo chmod +x /opt/tomcat/bin/setenv.sh
```

これにより、起動時の JVM に `-Dreport.dir=...` が渡され、Spring 側で自動的に上書きされます。

---

### 4.3 WAR ファイルの配置

#### 手順：

```bash
# Tomcat を停止（安全な再デプロイのため）
sudo systemctl stop tomcat

# 旧 WAR および展開済フォルダ削除
sudo rm -rf /opt/tomcat/webapps/atrs*
sudo rm -rf /opt/tomcat/work/Catalina/localhost/atrs*

# 新しい WAR を配置
sudo cp ~/workspace/atrs/atrs-web/target/atrs.war /opt/tomcat/webapps/
```

> ファイル名が `atrs.war` であれば、アクセス URL は `http://localhost:8080/atrs/` になります。

---

### 4.4 Tomcat の起動とログ確認

#### 起動：

```bash
sudo systemctl start tomcat
```

#### ログ監視（起動エラー確認）：

```bash
sudo tail -f /opt/tomcat/logs/catalina.out
```

#### 確認すべきログメッセージ：

* `Deployment of web application archive ... has finished`
* `Context [/atrs] startup failed` が出ていない
* `report.dir` のパスで例外が発生していない（`AccessDeniedException` など）

---

### 4.5 ブラウザからのアクセス確認

```text
http://localhost:8080/atrs/
```

ブラウザでこの URL にアクセスし、トップページが表示されることを確認してください。

---

### 4.6 よくある起動エラーと対処方法

| 現象                               | 原因                                     | 対処方法                                            |
| -------------------------------- | -------------------------------------- | ----------------------------------------------- |
| `Context [/atrs] startup failed` | WAR 内部の設定ミス（DB 接続、ファイル書き込み失敗など）        | `catalina.out` で `Exception` や `Caused by:` を確認 |
| `AccessDeniedException: /atrs`   | デフォルト `report.dir=/atrs/...` に書き込みできない | `setenv.sh` で適切な書き込み可能パスを指定し、該当ディレクトリを作成しておく    |
| コンテキストが `/atrs-web/` になる         | WAR 名が `atrs-web.war` などになっている         | `atrs.war` にリネームして `/webapps/` に配置              |
| Spring の Bean 初期化エラー             | DB 設定不一致、プロパティ未注入、Bean 定義ミス            | `atrs-infra.properties` の内容と PostgreSQL 側設定を再確認 |

---



## 第5章 ATRS の動作確認

本章では、Tomcat にデプロイされた ATRS アプリケーションが正常に動作しているかを検証します。Web ブラウザからのアクセス確認とともに、PostgreSQL に保存されたデータの整合性チェックやログによる異常検出も行います。

---

### 5.1 ブラウザによる表示確認

#### 5.1.1 トップページの表示

ブラウザを起動し、以下の URL にアクセスしてください：

```
http://localhost:8080/atrs/
```

**期待される動作：**

* 「空席照会」「会員登録」「ログイン」などのボタンが表示されたトップページが開く。
* スタイルや画像が正しく表示される。

#### 表示されない場合のチェック：

* Tomcat が起動しているか確認：

  ```bash
  sudo systemctl status tomcat
  ```

* WAR ファイルが `/opt/tomcat/webapps/atrs.war` に存在しているか確認。

* `catalina.out` にエラーログ（`Exception`, `Caused by:`）がないか確認：

  ```bash
  sudo grep -i exception /opt/tomcat/logs/catalina.out
  ```

---

### 5.2 基本操作の動作確認

以下の操作を行い、ATRS の基本機能が動作しているかを確認します。

| 操作手順          | 確認ポイント                          |
| ------------- | ------------------------------- |
| 会員登録          | 「登録が完了しました」などのメッセージが表示されること。    |
| ログイン          | ヘッダー部にログインユーザー名が表示されること。        |
| 空席照会          | 出発地・到着地・日付を指定して検索 → 一覧が表示されること。 |
| フライト選択 → 予約確定 | 「予約が完了しました」が表示されること。            |
| マイページ確認       | 直前に登録した予約情報が正しく表示されること。         |

> **初期テスト用会員**として以下の情報が含まれている場合があります：
>
> * 会員番号: `0000000002`
> * パスワード: `aaaaa11111`

---

### 5.3 データベースへの反映確認

アプリケーション操作で登録されたデータが、PostgreSQL に正常に反映されているかを確認します。

#### 5.3.1 会員情報の確認

```bash
sudo -u postgres psql -d atrs -c \
"SELECT customer_no, kanji_family_name FROM MEMBER ORDER BY customer_no DESC LIMIT 1;"
```

* 登録した会員の名前と番号が表示されること。

#### 5.3.2 予約情報の確認

取得した `customer_no` を使って、予約データを抽出：

```bash
sudo -u postgres psql -d atrs -c \
"SELECT * FROM RESERVATION WHERE customer_no = '取得した顧客番号';"
```

さらに紐づくフライト情報も確認：

```bash
sudo -u postgres psql -d atrs -c \
"SELECT * FROM RESERVE_FLIGHT WHERE reserve_id IN (SELECT reserve_id FROM RESERVATION WHERE customer_no = '取得した顧客番号');"
```

---

### 5.4 ログによる最終確認

#### 5.4.1 Tomcat ログ（`catalina.out`）

```bash
sudo grep -i exception /opt/tomcat/logs/catalina.out
```

* `Exception`, `FileSystemException`, `NullPointerException` などが出ていないかを確認。

#### 5.4.2 PostgreSQL ログ

PostgreSQL のエラーログ（ソースビルド時）：

```bash
sudo grep -i error /opt/pgsql/data/logfile
```

APT 版の場合：

```bash
sudo grep -i error /var/log/postgresql/postgresql-15-main.log
```

---

### 5.5 補足：帳票出力の確認

「予約履歴出力」など帳票を生成する機能を使うと、`report.dir` に指定したディレクトリに PDF 等のファイルが出力されます。

```bash
ls /opt/tomcat/var/reports/reservation
```

出力された帳票を PDF ビューアで開くことで、帳票機能が動作していることを確認できます。

---

## 6. 開発環境での簡易起動（Cargo プラグイン）

本番用 Tomcat10 にデプロイする前に、「手早く動作確認したい」「IDE から起動したい」といった開発用途向けに、Maven の Cargo プラグイン経由でアプリケーションを起動することができます。

### 手順

1. ソースコードを展開したディレクトリ（`pom.xml` のあるルート）に移動してビルドします。

   ```bash
   mvn clean install -P default
   ```

2. `atrs-web` モジュールを対象に、Cargo プラグインで組み込み Tomcat を起動します。

   ```bash
   mvn cargo:run -P default -f atrs-web/pom.xml
   ```

* `-P default`：`default` プロファイル（PostgreSQL や共通設定）を使用
* `cargo:run`：Maven が自動で Tomcat をダウンロード・起動し、`http://localhost:8080/atrs/` に展開します

> **ポイント**
>
> * 本手順は開発／動作確認用です。本番環境では第7章に従い、ビルド済 WAR を Tomcat10 へデプロイしてください。
> * IDE からも同じコマンドを呼び出せるため、コード変更→即リロードのサイクルが高速化できます。

---

