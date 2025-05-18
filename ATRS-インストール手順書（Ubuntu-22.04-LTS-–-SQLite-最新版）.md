
## 第1章 はじめに

### 1.1 本書の目的

本書は、航空券予約システム「ATRS（Airline Ticket Reservation System）」を、**Ubuntu 22.04 LTS 上で SQLite を用いて構築・起動する手順**をまとめた技術ガイドです。対象は開発・検証目的であり、**ファイルベースで軽量な SQLite を用いて構築を簡素化**する一方、設定やスクリプト変換に必要なポイントも丁寧に解説します。

### 1.2 背景と構成技術

ATRS は NTTソフトウェアイノベーションセンタが公開する学習用 Java Web アプリケーションです。従来 PostgreSQL を前提としていましたが、**軽量化・セットアップ簡略化のため SQLite 対応を追加**しています。

本構築ガイドでは、以下の技術スタックを用います：

| 項目          | 使用技術 / バージョン例                                  |
| ----------- | ---------------------------------------------- |
| OS          | Ubuntu 22.04 LTS                               |
| Java        | OpenJDK 21.0.7 (`openjdk-21-jdk`)              |
| Maven       | 3.8.6 以上                                       |
| SQLite      | 3.41 以降（[公式ソース](https://www.sqlite.org) からビルド） |
| JDBC Driver | `org.xerial:sqlite-jdbc:3.40.1.0`              |
| Spring      | Spring Framework 6.x（Jakarta EE 10 対応）         |
| Tomcat      | 10.1.x（バイナリ版／`/opt/tomcat` に配置）                |
| ビルド方式       | Maven マルチモジュール構成                               |
| デプロイ形態      | `atrs.war` を Tomcat にデプロイ                      |
| DB 接続方法     | SQLite ファイルに対する `JDBC URL` での直接接続              |

> PostgreSQL ではなく SQLite を用いることで、開発初期や教育・評価用途でのセットアップを高速化できます。ただし、SQL 文法や機能（制約・関数等）に差異があるため、スクリプトや設定の調整が必要です。

---

### 1.3 カバーする範囲

本ガイドは、以下の作業ステップを対象とします：

* SQLite の公式ソースからのビルドと CLI 環境の準備
* ATRS プロジェクトの取得と SQLite 向けプロパティ設定（Spring/Tomcat/Maven）
* PostgreSQL 用 SQL スクリプトの SQLite 向け書き換え
* SQL の一括投入とエラー対処、`.db` ファイルの生成
* WAR ビルドと Tomcat へのデプロイ
* UI テストおよびテーブル・データ検証

### 1.4 対象読者と前提条件

この手順書は、以下のスキルや環境を持つ開発者・検証担当者を想定しています：

#### 技術スキル（読者要件）

* Linux CLI（`cd`, `vim`, `sudo`, `systemctl` 等）に習熟
* Maven プロジェクトのビルド経験（マルチモジュール含む）
* Spring Framework の設定構成への理解
* SQLite／JDBC の基本的な仕組みの理解

#### 環境条件

* Ubuntu 22.04 LTS（sudo 権限あり）
* インターネットに接続可能（GitHub / Maven Central 等にアクセスできる）
* ファイアウォールやプロキシの制限が適切に制御されている

---

### 1.5 本構成の特徴と注意点

* **SQLite 対応は公式ではないため**、SQL 構文や JDBC 設定にカスタマイズが必要です。
* ATRS の一部スクリプトは PostgreSQL 前提（シーケンス／関数）となっており、\*\*手動修正（アンローリング）\*\*が発生します。
* JDBC ドライバには `org.xerial` 製の `sqlite-jdbc` を使用し、**username/password は不要**です。
* **トランザクションの扱いや型の曖昧性**など、SQLite 独自の注意事項に留意してください。

---


## 第2章 SQLite 環境の構築（ソースビルド）

SQLite はファイルベースで軽量な RDBMS ですが、Ubuntu 標準パッケージではやや古いバージョンが提供されることがあります。そのため、ここでは **公式配布のソースコードから SQLite をビルドしてインストール**します。

---

### 2.1 ビルドに必要なパッケージの導入

まず、SQLite のビルドに必要な開発ツールやライブラリをインストールします。

```bash
sudo apt update
sudo apt install -y build-essential libreadline-dev wget tar
```

| パッケージ名            | 用途                          |
| ----------------- | --------------------------- |
| `build-essential` | gcc / make など C/C++ ビルド環境一式 |
| `libreadline-dev` | CLI 操作補助ライブラリ               |
| `wget`, `tar`     | ソース取得と展開用                   |

---

### 2.2 SQLite ソースのダウンロード

公式サイトから最新版の SQLite 自動構成パッケージ（`sqlite-autoconf`）を取得します。

```bash
cd /usr/local/src
sudo wget https://www.sqlite.org/2025/sqlite-autoconf-3410200.tar.gz
sudo tar zxvf sqlite-autoconf-3410200.tar.gz
cd sqlite-autoconf-3410200
```

> **バージョン番号（3410200）は SQLite 3.41.2.0 を意味します**。新しいバージョンが必要な場合は [https://www.sqlite.org/download.html](https://www.sqlite.org/download.html) を確認してください。

---

### 2.3 コンパイルとインストール

以下のコマンドで SQLite をビルドし、`/usr/local` にインストールします。

```bash
./configure --prefix=/usr/local
make -j$(nproc)
sudo make install
```

| オプション                 | 説明                  |
| --------------------- | ------------------- |
| `--prefix=/usr/local` | インストール先を指定（システム共通）  |
| `make -j$(nproc)`     | マルチコアを活かした並列ビルドで高速化 |

---

### 2.4 バージョンの確認とパスの反映

インストールが成功したら、バージョンを確認します。

```bash
/usr/local/bin/sqlite3 --version
```

出力例：

```
3.41.2 2025-03-20 15:12:04  <略>
```

### 2.5 システムにパスを通す（オプション）

後続の作業で `sqlite3` コマンドを簡便に使用するため、`/usr/local/bin` を優先パスとして追加します。

```bash
echo 'export PATH=/usr/local/bin:$PATH' | sudo tee /etc/profile.d/sqlite.sh
source /etc/profile.d/sqlite.sh
```

> これにより、ターミナル起動時に `/usr/local/bin/sqlite3` が最初に優先されます。

---

### 2.6 動作確認

```bash
sqlite3
```

プロンプトに切り替われば成功です：

```
SQLite version 3.41.2 2025-03-20 15:12:04
Enter ".help" for usage hints.
sqlite>
```

`.exit` または `Ctrl+D` で終了できます。

---

### 2.7 空の DB ファイル作成

アプリケーションで使用する SQLite データベースファイルを作成しておきます。

```bash
mkdir -p ~/atrs/data
sqlite3 ~/atrs/data/atrs.db ".databases"
```

* データベースファイル `atrs.db` は存在しなければ作成されます。
* Spring / Tomcat の接続設定でこのファイルパスを使用します。

---


## 第3章 アプリケーション設定の変更（Spring / Maven / Tomcat）

この章では、ATRS アプリケーションのソースコードを GitHub から取得した後、SQLite を利用する構成に合わせて **Spring の接続設定、Maven のビルド設定、Tomcat のリソース定義**を変更します。

---

### 3.1 ATRS ソースコードの取得

ATRS（Airline Ticket Reservation System）は [Macchinetta](https://macchinetta.github.io/) によって公開されている教育用の Web アプリケーションです。

#### 手順

```bash
cd ~
mkdir -p workspace/atrs
cd workspace/atrs
git clone --branch 1.11.0.RELEASE https://github.com/Macchinetta/atrs.git
cd atrs
```

#### 備考

* `--branch 1.11.0.RELEASE` により安定版を取得します。
* マルチモジュール Maven プロジェクト構成（`atrs-web`, `atrs-domain`, `atrs-env`, `atrs-initdb` など）が展開されます。
* 今後の設定変更はこのクローンされたプロジェクトに対して行います。

---

### 3.2 Spring プロパティ設定の変更

ATRS は `atrs-env` モジュール配下の `atrs-infra.properties` ファイルでデータベース接続設定を管理しています。

#### 対象ファイル

```
atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties
```

#### 修正内容（diff形式）

```diff
-database=POSTGRESQL
+database=SQLITE

-database.url=jdbc:postgresql://localhost:5432/atrs
+database.url=jdbc:sqlite:/home/youruser/atrs/data/atrs.db

-database.driverClassName=org.postgresql.Driver
+database.driverClassName=org.sqlite.JDBC

-database.username=postgres
-database.password=postgres
+database.username=
+database.password=
```

#### 注意事項

* `database.url` のファイルパスは絶対パスを推奨。
* SQLite はユーザー・パスワード不要です。

---

### 3.3 Maven POM 設定の変更

SQLite 用のビルドプロファイルを `atrs-initdb/pom.xml` に追加します。これにより、SQL スクリプトを SQLite に自動で適用可能になります。

#### 対象ファイル

```
atrs-initdb/pom.xml
```

#### プロファイルの追加例

```xml
<profile>
  <id>integration-test-sqlite</id>
  <properties>
    <db.url>jdbc:sqlite:${project.basedir}/../data/atrs.db</db.url>
    <db.driver>org.sqlite.JDBC</db.driver>
    <db.groupId>org.xerial</db.groupId>
    <db.artifactId>sqlite-jdbc</db.artifactId>
    <db.version>3.40.1.0</db.version>
    <db.username></db.username>
    <db.password></db.password>
    <db.encoding>UTF-8</db.encoding>
    <db.delimiterType>row</db.delimiterType>
  </properties>
</profile>
```

#### 依存ライブラリの追加（dependencies セクション内）

```xml
<dependency>
  <groupId>org.xerial</groupId>
  <artifactId>sqlite-jdbc</artifactId>
  <version>3.40.1.0</version>
</dependency>
```

---

### 3.4 Tomcat の JDBC リソース変更（任意）

Tomcat の JNDI 機能を使って SQLite に接続する場合は、`$CATALINA_BASE/conf/Catalina/localhost/atrs.xml` に以下のような定義を追加します。

#### 例：`atrs.xml`

```xml
<Context>
  <Resource name="jdbc/AtrsDS"
            auth="Container"
            type="javax.sql.DataSource"
            factory="org.apache.tomcat.jdbc.pool.DataSourceFactory"
            driverClassName="org.sqlite.JDBC"
            url="jdbc:sqlite:/home/youruser/atrs/data/atrs.db"
            maxActive="10"
            initialSize="1"
            defaultAutoCommit="true"/>
</Context>
```

> SQLite はファイル単体なので、JNDI を使わずアプリケーション側で接続しても問題ありません（Tomcat 依存を減らせる）。

---

### 3.5 その他調整事項（環境依存）

| 項目           | 設定例                                     | 備考                     |
| ------------ | --------------------------------------- | ---------------------- |
| `report.dir` | `/opt/tomcat/var/reports/reservation`   | 帳票出力先の書き込み可能なディレクトリを指定 |
| Java バージョン   | OpenJDK 21                              | Spring 6.x 対応要件        |
| JDBC URL     | `jdbc:sqlite:/absolute/path/to/atrs.db` | 相対パスだと不安定              |

---

### 3.6 設定後の検証（validate）

以下コマンドで設定が正しく Maven に反映されているか確認できます：

```bash
cd ~/workspace/atrs/atrs
mvn validate -P integration-test-sqlite
```

---

## ✅ この章で得られる成果

| 項目                | 説明                                          |
| ----------------- | ------------------------------------------- |
| ソース取得完了           | `git clone` によって ATRS プロジェクトを取得             |
| SQLite 用プロパティ変更完了 | Spring の接続設定を PostgreSQL → SQLite に切り替え     |
| Maven プロファイル整備    | SQLite 用の `sql:execute` などが Maven から実行可能になる |
| JDBC リソース構成（任意）   | JNDI 経由で SQLite を使いたい場合の `Context` 定義例を習得   |

---

## 第4章 SQL スクリプトの変換と整備（PostgreSQL → SQLite）

ATRS プロジェクトには、PostgreSQL 向けの SQL スクリプト（スキーマ定義・初期データ投入など）が `atrs-initdb` モジュール内に含まれています。本章では、それらを **SQLite で正常に動作するよう文法変換・調整**する手順を解説します。

### 4.1 対象ディレクトリとコピー元

#### 元ファイル（PostgreSQL 用）

```
atrs-initdb/src/main/resources/sql/
```

#### コピー先（SQLite 用）

以下に専用ディレクトリを作成し、編集作業を行います。

```bash
mkdir -p atrs-initdb/src/main/resources/sql-sqlite
cp atrs-initdb/src/main/resources/sql/* \
   atrs-initdb/src/main/resources/sql-sqlite/
```

---

## 4.2 共通的な修正ルール

PostgreSQL と SQLite の文法上の相違により、以下の変更を一貫して適用します。

| PostgreSQL 特有構文            | SQLite 向けの代替                        | 補足                                 |
| -------------------------- | ----------------------------------- | ---------------------------------- |
| `SERIAL`（自動採番）             | `INTEGER PRIMARY KEY AUTOINCREMENT` | SQLite 固有の主キー採番構文                  |
| `DROP TABLE ... CASCADE`   | `DROP TABLE ...`                    | SQLite に `CASCADE` オプションはない        |
| `CREATE SEQUENCE`          | 削除                                  | SQLite はシーケンス未対応。AUTOINCREMENT を使用 |
| `BOOLEAN`, `TRUE`, `FALSE` | `INTEGER`, `1`, `0`                 | SQLite には `BOOLEAN` 型が存在しない        |
| `localtimestamp`           | `CURRENT_TIMESTAMP`                 | SQLite の日付関数で代替                    |
| `::TYPE`（型キャスト）            | 不要                                  | SQLite は型キャスト演算子をサポートしない           |

---

## 4.3 スクリプトごとの修正ポイント

### ① `00000_drop_all_tables.sql`

```diff
-DROP TABLE IF EXISTS MEMBER CASCADE;
+DROP TABLE IF EXISTS MEMBER;

-- 全 DROP 文から `CASCADE` を削除
```

* SQLite では `CASCADE` オプションは文法エラーとなるため、すべて除去。
* `IF EXISTS` は引き続き使用可能です。

---

### ② `00100_create_all_tables.sql`

```diff
-CREATE TABLE MEMBER (
-  CUSTOMER_NO SERIAL PRIMARY KEY,
+CREATE TABLE MEMBER (
+  CUSTOMER_NO INTEGER PRIMARY KEY AUTOINCREMENT,
```

* `SERIAL` → `INTEGER PRIMARY KEY AUTOINCREMENT` に統一
* 他のテーブルについても `BOOLEAN` を `INTEGER` に置換（例：`IS_ACTIVE BOOLEAN` → `IS_ACTIVE INTEGER`）

---

### ③ `00230_insert_member.sql`

```diff
-INSERT INTO MEMBER_LOGIN (..., localtimestamp, FALSE);
+INSERT INTO MEMBER_LOGIN (..., CURRENT_TIMESTAMP, 0);
```

* PostgreSQL の `localtimestamp` → SQLite の `CURRENT_TIMESTAMP`
* `FALSE` → `0`、`TRUE` → `1` にそれぞれ置換

---

### ④ `00240_insert_peak_time.sql`, `00250_insert_flight.sql`（動的スクリプト）

* PostgreSQL 版では PL/pgSQL によるループ処理が使われていますが、SQLite では未対応です。
* \*\*静的にアンローリング（展開）\*\*して、複数の `INSERT` 文に書き換えます。

例：`00240_insert_peak_time.sql`

```sql
INSERT INTO PEAK_TIME
  (PEAK_TIME_CD, PEAK_START_DATE, PEAK_END_DATE, MULTIPLICATION_RATIO)
VALUES
  ('PT2024', '2024-03-19', '2024-03-25', 125),
  ('PT2025', '2025-03-19', '2025-03-25', 125);
```

> 年数や日数は固定的に記述。スクリプトの可読性と保守性を優先します。

---

## 4.4 変換作業のベストプラクティス

| 作業項目      | 推奨方法                                              |
| --------- | ------------------------------------------------- |
| 大量置換      | `sed`, `perl`, `vim` の正規表現で一括変換                   |
| 差分確認      | Git の `diff` または Visual Studio Code などの比較機能を利用    |
| 動作確認      | `sqlite3 atrs.db` による `.tables`, `SELECT` による検証   |
| テスト実行（後述） | `mvn test -P integration-test-sqlite` による結合テスト確認  |
| ファイル管理    | `sql/`（PostgreSQL）と `sql-sqlite/`（SQLite）を分離し併存管理 |

---

## 4.5 ファイル構成の最終イメージ

```
atrs-initdb/
└── src/
    └── main/
        └── resources/
            ├── sql/               # PostgreSQL 用
            └── sql-sqlite/        # SQLite 向け変換済み
```

---

## 4.6 変換が不要なスクリプト

以下のファイルは基本的に文法変更が不要です（定数INSERTや単純なテーブル定義のみ）：

| ファイル名                            | 備考                          |
| -------------------------------- | --------------------------- |
| `00200_insert_fixed_value.sql`   | 値挿入のみ、型依存なし                 |
| `00210_insert_route.sql`         | 同上                          |
| `00220_insert_flight_master.sql` | フライトマスタの定義と固定値挿入            |
| `00300_insert_sample_login.sql`  | ID/PASS サンプル投入用、日付・論理型に注意のみ |

---

## ✅ この章の成果まとめ

| 成果物                           | 内容                                                          |
| ----------------------------- | ----------------------------------------------------------- |
| `sql-sqlite/` ディレクトリ作成        | SQLite 用のスクリプト置き場を作成                                        |
| DROP 文 `CASCADE` 削除           | SQLite 非対応の構文を排除                                            |
| `SERIAL` → `AUTOINCREMENT` 変換 | 自動採番フィールドを SQLite 対応構文に置換                                   |
| 日付・論理値の記法調整                   | `localtimestamp` → `CURRENT_TIMESTAMP`、`TRUE/FALSE` → `1/0` |
| PL/pgSQL を手動展開                | ループ型スクリプトを静的に列挙形式に書き換え                                      |




---

## 第5章 SQL スクリプトの一括適用とエラーハンドリング

本章では、第4章で整備した SQLite 用 SQL スクリプトを **Maven プロファイルを用いて一括適用**し、ATRS システムに必要なテーブルおよび初期データをセットアップする手順を解説します。また、適用中に発生しやすいエラーの原因とその対処方法についても詳述します。

---

### 5.1 実行準備：Maven プロファイルの確認

すでに `atrs-initdb/pom.xml` に定義済みのプロファイル `integration-test-sqlite` を使用します。

```xml
<profile>
  <id>integration-test-sqlite</id>
  <properties>
    <database>SQLITE</database>
    <database.driverClassName>org.sqlite.JDBC</database.driverClassName>
    <database.url>jdbc:sqlite:${project.basedir}/../../data/atrs.db</database.url>
    <database.username></database.username>
    <database.password></database.password>
    <database.encoding>UTF-8</database.encoding>
    <database.delimiterType>row</database.delimiterType>
  </properties>
</profile>
```

> `database.url` のパスは、`atrs.db` の実ファイル位置に合わせて相対／絶対いずれかに調整してください。

---

### 5.2 SQL 一括実行コマンド

```bash
cd ~/workspace/atrs/atrs-initdb

# クリーンビルド＋SQL 適用の実行
mvn clean sql:execute -P integration-test-sqlite 2>&1 | tee migrate.log
```

| コマンド                         | 意味                                 |
| ---------------------------- | ---------------------------------- |
| `mvn clean`                  | 過去のビルドキャッシュや `.class` を削除          |
| `sql:execute`                | `sql-sqlite/` ディレクトリにあるスクリプトを順番に適用 |
| `-P integration-test-sqlite` | SQLite 用のプロファイルを選択                 |
| `tee migrate.log`            | 標準出力とログファイルの両方に出力。後からエラー確認しやすくなる   |

---

### 5.3 適用結果の確認

#### 成功例ログ末尾

```
[INFO] BUILD SUCCESS
```

成功していれば、すべてのスキーマ・データが問題なく SQLite に適用されています。

#### 簡易チェック

```bash
grep "\[ERROR\]" migrate.log
```

エラー行がない場合、基本的にはすべてのスクリプト適用に成功しています。

---

### 5.4 よくあるエラーと対処法

以下は SQLite に特有、あるいは変換漏れで生じやすいエラーの一覧とその対策です。

| エラー種別             | 例メッセージ・現象                                    | 原因                                       | 対処方法                                                        |
| ----------------- | -------------------------------------------- | ---------------------------------------- | ----------------------------------------------------------- |
| **構文エラー**         | `near "CASCADE"` など                          | PostgreSQL 専用構文（DROP CASCADE 等）が残っている    | 該当 SQL ファイルから `CASCADE`, `SERIAL`, `SEQUENCE` 等を削除          |
| **型定義エラー**        | `unrecognized token: "BOOLEAN"`              | `BOOLEAN` 型は SQLite 非対応                  | `BOOLEAN` → `INTEGER`、`TRUE` → `1`、`FALSE` → `0` に書き換える     |
| **ファイルロックエラー**    | `database is locked`                         | 複数プロセスが SQLite に同時接続                     | アプリ側のコネクションプールサイズを 1 に制限：`maximum-pool-size=1` 等            |
| **オートインクリメント不正**  | `table has more than one primary key`        | `PRIMARY KEY AUTOINCREMENT` が複数フィールドに誤設定 | 対象テーブルの ID フィールドだけを `INTEGER PRIMARY KEY AUTOINCREMENT` にする |
| **SQL スクリプト順序ミス** | `foreign key mismatch`, `table not found` など | テーブル作成・削除順序が正しくない                        | DROP/CREATE 順を調整。依存テーブルが先に存在／削除されるように書き直す                   |

---

### 5.5 スクリプト整備チェックポイント

| チェック項目                     | 確認方法・期待値                                             |
| -------------------------- | ---------------------------------------------------- |
| `sql-sqlite/` に全 SQL が存在する | 10本前後の SQL ファイルがすべて配置されている                           |
| `DROP` 文に `CASCADE` がない    | `grep -i cascade sql-sqlite/*.sql` で該当なし             |
| `SERIAL` を使っていない           | `grep -i serial sql-sqlite/*.sql` で該当なし              |
| `AUTOINCREMENT` の指定が適正     | `INTEGER PRIMARY KEY AUTOINCREMENT` が主キー列にのみ使われていること |
| テーブルとデータが想定通り作成されている       | `.tables` で一覧確認、`SELECT COUNT(*)` で件数チェック            |

---

### 5.6 補足：データ内容の簡易検証

```bash
sqlite3 ~/atrs/data/atrs.db ".tables"
sqlite3 ~/atrs/data/atrs.db "SELECT COUNT(*) FROM MEMBER;"
```

これにより、実際にテーブルが作成され、データが投入されているかを CLI で確認できます。

---

### ✅ この章の成果まとめ

| 成果物                  | 内容                                                     |
| -------------------- | ------------------------------------------------------ |
| SQLite 用 SQL 適用      | `sql-sqlite/` 配下のスクリプトを Maven 経由で一括実行                  |
| ログファイル `migrate.log` | エラーの有無、成功確認のログを格納                                      |
| エラー処理テンプレート化         | よくあるエラーとその対処法を整理し、変換精度と実行安定性を確保                        |
| DB 検証の CLI 確認        | SQLite CLI による `.tables` および `SELECT` で作成・投入結果を確認可能にした |


---

## 第6章 ATRS アプリケーションのビルド（Maven）

ATRS プロジェクトは Maven によるマルチモジュール構成で構成されており、最終的には `atrs-web` モジュールから `.war` ファイルを生成します。本章では、SQLite 対応設定済みの状態でアプリケーション全体をビルドする手順をまとめます。

---

### 6.1 前提：`report.dir` の適切な設定

ATRS には予約履歴の帳票（PDF）出力機能があり、アプリケーション起動時に `report.dir` に指定されたディレクトリに出力用ファイルを生成します。

#### デフォルト設定の問題点

```properties
report.dir=/atrs/reports/reservation
```

このパスは Linux のルート直下に位置し、通常の Tomcat 実行ユーザーでは書き込み権限がないため、**起動時に `AccessDeniedException` が発生**します。

---

#### 対応：書き込み可能な安全なパスに変更

```properties
report.dir=/opt/tomcat/var/reports/reservation
```

#### 編集対象ファイル：

```
atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties
```

#### 変更例（diff）

```diff
-report.dir=/atrs/reports/reservation
+report.dir=/opt/tomcat/var/reports/reservation
```

> **注意：** このプロパティを修正せずに WAR をビルドすると、Tomcat 起動後に帳票出力が失敗するため、必ず **ビルド前に修正**してください。

---

### 6.2 Maven ビルドの実行

以下のコマンドにより、`.war` ファイルが生成されます。

#### 実行手順：

```bash
cd ~/workspace/atrs/atrs

# クリーンビルド（テストはスキップ）
mvn clean package -DskipTests
```

| コマンド          | 説明                                      |
| ------------- | --------------------------------------- |
| `clean`       | 既存の `target/` ディレクトリなどを削除（クリーンな状態から再構築） |
| `package`     | 各モジュールのコンパイルと WAR パッケージングを実行            |
| `-DskipTests` | 単体テスト（JUnit）をスキップし、ビルド時間を短縮             |

---

### 6.3 成果物（WAR ファイル）の確認

ビルドが成功すると、以下のパスに `atrs.war` が出力されます。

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

この `atrs.war` は、**次章で Tomcat にデプロイ**することでアプリケーションとして起動可能になります。

---

### 6.4 よくあるビルドエラーとその対処法

| エラー内容                          | 原因                                   | 対処方法                                                       |
| ------------------------------ | ------------------------------------ | ---------------------------------------------------------- |
| `Cannot resolve symbol` 系      | Maven による依存解決失敗                      | オフライン環境やプロキシ下の場合は `~/.m2/settings.xml` に proxy 設定を追加       |
| `AccessDeniedException: /atrs` | `report.dir` の設定が root 配下            | `report.dir` を `/opt/tomcat/...` のような書き込み可能ディレクトリに変更し、再ビルド |
| `OutOfMemoryError`（ビルド時）       | Java ヒープサイズ不足                        | `MAVEN_OPTS="-Xmx1024m"` を環境変数で指定してから `mvn` 実行             |
| `atrs-infra.properties` の設定ミス  | DB 接続先の JDBC URL／ユーザー名／パスワードが誤っている場合 | 該当箇所の設定ファイルを修正し、再ビルド                                       |

---

### 6.5 Maven ローカルキャッシュの確認と削除（必要時）

Maven の依存ライブラリは以下にキャッシュされます：

```bash
~/.m2/repository
```

#### キャッシュ削除（クリーンな状態から再ビルドしたい場合）

```bash
rm -rf ~/.m2/repository/org/sqlite
```

> SQLite JDBC ドライバに関連する依存関係を再取得させたい場合などに利用します。

---

### ✅ この章の成果まとめ

| 項目               | 内容                                            |
| ---------------- | --------------------------------------------- |
| `report.dir` の修正 | 書き込み可能なパスに変更済（Tomcat 配下など）                    |
| WAR ファイルの生成      | `atrs-web/target/atrs.war` に `.war` ファイルを出力成功 |
| テストなしでのビルド実行     | `mvn clean package -DskipTests` で高速に成果物生成     |
| 次章の準備が整った        | WAR の配置・Tomcat 起動に進める状態になった                   |


## 第7章 WAR のデプロイと Tomcat 起動確認

ATRS のビルドが完了したら、生成された WAR ファイルを Tomcat の `webapps/` 配下に配置し、アプリケーションを起動させます。Tomcat のバイナリ版を使用している前提で、JVM オプションを通じたシステムプロパティの設定方法やログ確認も含めて、確実なデプロイ手順を解説します。

---

### 7.1 デプロイ準備：Tomcat の停止と既存アプリの削除

安全にデプロイを行うため、まずは Tomcat を停止し、旧バージョンの WAR ファイルや展開済みフォルダを削除します。

#### 実行コマンド：

```bash
# Tomcat を停止
sudo systemctl stop tomcat

# 既存の atrs アプリケーションを削除
sudo rm -rf /opt/tomcat/webapps/atrs*
sudo rm -rf /opt/tomcat/work/Catalina/localhost/atrs*
```

> `work/` ディレクトリ内のキャッシュも削除しておくことで、確実に新しい WAR が展開されます。

---

### 7.2 WAR ファイルの配置

ビルド済みの WAR ファイルを `webapps/` 配下に配置します。

```bash
sudo cp ~/workspace/atrs/atrs-web/target/atrs.war /opt/tomcat/webapps/
```

> `atrs.war` というファイル名にすることで、Tomcat は `/atrs/` コンテキストとして自動展開します。

---

### 7.3 帳票出力ディレクトリの作成

`report.dir` に指定した出力先が存在しない場合、起動時にエラーとなるため、事前に作成しておきます。

#### 例：

```bash
sudo mkdir -p /opt/tomcat/var/reports/reservation
sudo chown -R tomcat:tomcat /opt/tomcat/var/reports
```

> `report.dir=/opt/tomcat/var/reports/reservation` に設定していることが前提です（第6章を参照）。

---

### 7.4 setenv.sh によるシステムプロパティ指定（任意）

アプリケーション内の `report.dir` プロパティは、Spring 側で `-Dreport.dir=...` により上書き可能です。

#### 手順：

```bash
sudo nano /opt/tomcat/bin/setenv.sh
```

内容例：

```bash
#!/bin/bash
export CATALINA_OPTS="$CATALINA_OPTS -Dreport.dir=/opt/tomcat/var/reports/reservation"
```

```bash
sudo chmod +x /opt/tomcat/bin/setenv.sh
```

> このファイルは Tomcat 起動時に自動的に読み込まれ、プロパティが JVM に渡されます。

---

### 7.5 Tomcat の起動

```bash
sudo systemctl start tomcat
```

---

### 7.6 起動確認とログ監視

アプリケーションが正常にデプロイされたか、ログで確認します。

#### ステータス確認：

```bash
sudo systemctl status tomcat
```

→ `active (running)` が表示されていれば OK。

#### ログ監視：

```bash
sudo tail -f /opt/tomcat/logs/catalina.out
```

#### 確認すべきメッセージ：

* `Deployment of web application archive [/opt/tomcat/webapps/atrs.war] has finished`
* `Context [/atrs] startup failed` → 出ていないこと
* `AccessDeniedException` → 出ていないこと
* `org.springframework.beans.factory.BeanCreationException` → Spring Bean の初期化失敗がないこと

---

### 7.7 アクセス確認

ブラウザを起動し、以下の URL にアクセスします：

```
http://localhost:8080/atrs/
```

#### 期待される動作：

* ATRS トップページが表示される（空席照会、ログイン、会員登録などのリンクあり）
* スタイルや画像が正しく読み込まれている
* エラーページが表示されない（HTTP 404 や 500 など）

---

### 7.8 よくあるトラブルと対処法

| 現象                                              | 原因                                          | 対処法                                              |
| ----------------------------------------------- | ------------------------------------------- | ------------------------------------------------ |
| `Context [/atrs] startup failed`                | WAR 内部の設定ミス、Bean 定義不正、DB 接続失敗など             | `catalina.out` を確認し、該当の `Exception` を探す          |
| `AccessDeniedException: /atrs`                  | `report.dir` が `/atrs/...` など root 所有ディレクトリ | `/opt/tomcat/...` などの書き込み可能な場所に変更し、再起動           |
| `/atrs-web/` にデプロイされてしまう                        | WAR ファイル名が `atrs-web.war` のまま               | ファイル名を `atrs.war` にリネームして再配置                     |
| `No suitable driver` や `ClassNotFoundException` | SQLite JDBC ドライバがクラスパスに存在しない                | Maven の依存設定に `org.xerial:sqlite-jdbc` が含まれているか確認 |

---

### ✅ この章のチェックリスト

| 項目                                              | 状態        |
| ----------------------------------------------- | --------- |
| WAR を `/opt/tomcat/webapps/` に配置済               | ✅         |
| 帳票出力用の `report.dir` を作成・権限付与済                   | ✅         |
| `setenv.sh` にプロパティを記述（必要に応じて）                   | ✅ or スキップ |
| Tomcat を起動し `http://localhost:8080/atrs/` にアクセス | ✅         |
| `catalina.out` に例外がないことを確認                      | ✅         |

---


## 第8章 動作確認とブラウザテスト

SQLite + Tomcat 環境で ATRS アプリケーションが正常に起動していることを前提とし、ブラウザを使用した画面遷移および主要機能の操作テストを行います。実データの反映やログイン／予約の一連の流れが問題なく動作するかを確認することで、SQLite 化が正しく反映されていることを検証します。

---

### 8.1 アクセス URL と初期表示確認

Tomcat が起動していることを確認した上で、以下の URL にアクセスします：

```
http://localhost:8080/atrs/
```

#### 期待される表示：

* ATRS のトップページが表示される
* 「空席照会」「会員登録」「ログイン」などのメニューが存在する
* エラー（HTTP 404 / 500）やスタイル崩れがない

---

### 8.2 会員登録のテスト

1. トップページ右上の「会員登録」をクリック
2. 任意の情報を入力し「登録」をクリック

#### 確認ポイント：

* 「会員登録が完了しました」メッセージが表示される
* 入力エラー（未入力や形式ミス）が適切にバリデーションされる

---

### 8.3 ログインのテスト

1. 登録した会員番号とパスワードを使用してログイン

#### 確認ポイント：

* ログイン後、ヘッダーに「ようこそ ○○さん」のように名前が表示される
* マイページリンクなどが表示されるようになる

---

### 8.4 空席照会と予約の流れ

1. 「空席照会」をクリックし、以下の項目を選択：

   * 出発地：東京
   * 到着地：札幌
   * 日付：未来の日付（例：翌月の任意日）

2. 「検索」ボタンを押すと、該当便の一覧が表示される

3. 任意の便を選択して「次へ進む」

4. 座席種別・搭乗者情報を入力し「予約を確定」

#### 確認ポイント：

* 「予約が完了しました」メッセージが表示される
* 同時に、予約番号などの確認情報が表示される
* SQLite に正しく INSERT が行われる（次章で確認）

---

### 8.5 マイページの予約確認

1. ログイン状態で「マイページ」をクリック

#### 確認ポイント：

* 直前に行った予約が一覧表示される
* 「搭乗日」「便名」「合計金額」などが正しく表示されている

---

### 8.6 帳票出力機能の確認（PDF）

1. 「マイページ」→任意の予約→「予約内容の印刷」

#### 確認ポイント：

* `report.dir` に指定されたディレクトリに PDF ファイルが出力されている

  ```bash
  ls /opt/tomcat/var/reports/reservation
  ```

* PDF ファイルを開くと、予約内容が帳票として適切に出力されている

> `setenv.sh` で `-Dreport.dir=...` を設定していることが前提です（第7章参照）。

---

### 8.7 エラーが発生した場合のチェックポイント

| 症状                           | 原因の例                                  | 対処法                                        |
| ---------------------------- | ------------------------------------- | ------------------------------------------ |
| 画面が真っ白／HTTP 500 エラー          | WAR 内の設定不備（JDBC URL、プロファイル不一致など）      | `catalina.out` を確認し、Bean 初期化エラー等を特定        |
| ログインできない                     | MEMBER／MEMBER\_LOGIN テーブルが空、またはデータ不整合 | 初期データが投入されているか確認、第5章の SQL スクリプト再適用         |
| 予約が失敗／「席がありません」などが出る         | フライト／座席マスタの初期データが不足                   | `insert_flight.sql` などが適用されているか確認          |
| 帳票出力で FileSystemException 発生 | `report.dir` のパスが存在しない or 書き込み権限がない   | 該当ディレクトリを作成＆Tomcat 実行ユーザーに chown する（第7章参照） |

---

### ✅ この章のチェックリスト

| テスト項目            | 結果          |
| ---------------- | ----------- |
| トップページ表示         | ✅ 成功        |
| 会員登録が完了する        | ✅ 成功        |
| ログイン後に会員名が表示される  | ✅ 成功        |
| 空席照会ができる         | ✅ 成功        |
| 予約が確定し予約番号が表示される | ✅ 成功        |
| マイページに予約履歴が反映される | ✅ 成功        |
| 帳票ファイルが生成される     | ✅ or 対処中    |
| 重大な例外がログに出ていない   | ✅ 成功（ログ確認済） |

---

### 補足：初期データのログイン情報（例）

初期投入スクリプトに含まれるテスト用会員を使うことで、動作確認が容易になります。

| 会員番号         | パスワード        |
| ------------ | ------------ |
| `0000000002` | `aaaaa11111` |

> 必ずしも存在するとは限らないため、投入状況は第5章の SQL 実行結果または `.db` ファイルから確認してください。

---


## 第9章 SQLite データの検証（CLI での確認）

ATRS アプリケーションの動作確認後は、実際に **SQLite データベースファイル（`atrs.db`）の中身を確認**することで、データの永続性や整合性を検証できます。本章では、SQLite CLI ツールを使ってスキーマ構造やデータ内容をチェックする方法を紹介します。

---

### 9.1 SQLite CLI の起動

SQLite をソースビルドまたは APT インストール済であることを前提とします。

```bash
sqlite3 ~/atrs/data/atrs.db
```

起動すると次のようなプロンプトが表示されます：

```text
SQLite version 3.41.2 2025-04-10 00:00:00
Enter ".help" for usage hints.
sqlite>
```

---

### 9.2 テーブル一覧の確認

```sql
.tables
```

#### 出力例：

```
FLIGHT                MEMBER               RESERVE_FLIGHT
MEMBER_LOGIN          RESERVATION          ...
```

> ATRS に含まれる主要テーブルがすべて表示されていれば、スクリプト適用が成功していると判断できます。

---

### 9.3 テーブル定義の確認（スキーマ）

任意のテーブル構造を確認するには：

```sql
.schema MEMBER
```

#### 出力例（一部）：

```sql
CREATE TABLE MEMBER (
  CUSTOMER_NO INTEGER PRIMARY KEY AUTOINCREMENT,
  KANJI_FAMILY_NAME TEXT NOT NULL,
  ...
);
```

> `AUTOINCREMENT` 付きの主キー、TEXT 型、NOT NULL 制約などが正しく反映されているか確認します。

---

### 9.4 データ件数の確認（SELECT COUNT）

アプリケーション操作後の各テーブルの件数を確認します。

```sql
SELECT COUNT(*) FROM MEMBER;
SELECT COUNT(*) FROM RESERVATION;
SELECT COUNT(*) FROM RESERVE_FLIGHT;
```

#### 参考値（初期状態 or 予約後）：

| テーブル名           | 期待される件数例 |
| --------------- | -------- |
| MEMBER          | 2～10 件   |
| RESERVATION     | 1～数件     |
| RESERVE\_FLIGHT | 1～数件     |

---

### 9.5 予約データの内容確認

最新の会員番号（`CUSTOMER_NO`）に紐づく予約を確認：

```sql
SELECT CUSTOMER_NO FROM MEMBER ORDER BY CUSTOMER_NO DESC LIMIT 1;
```

その会員番号を元に：

```sql
SELECT * FROM RESERVATION WHERE CUSTOMER_NO = '取得した番号';
```

さらに、その予約に紐づくフライト情報：

```sql
SELECT * FROM RESERVE_FLIGHT WHERE RESERVE_ID IN (
  SELECT RESERVE_ID FROM RESERVATION WHERE CUSTOMER_NO = '取得した番号'
);
```

---

### 9.6 帳票出力とファイルパスの確認（オプション）

帳票機能を有効にしている場合は、以下のようにファイル出力ディレクトリを確認します：

```bash
ls /opt/tomcat/var/reports/reservation
```

出力された PDF のタイムスタンプやファイル名（`予約番号.pdf` など）を確認してください。

---

### 9.7 SQLite ファイルサイズと更新確認

```bash
ls -lh ~/atrs/data/atrs.db
```

> 予約や登録操作の後にファイルサイズが増加していることを確認すると、永続化が機能している証明となります。

---

### 9.8 SQLite CLI の終了

```sql
.quit
```

または `Ctrl+D`（Unix/Linux）で終了します。

---

## ✅ この章の検証ポイントまとめ

| チェック項目                           | 結果          |
| -------------------------------- | ----------- |
| `.tables` で全テーブルが表示される           | ✅ 成功        |
| `.schema` でスキーマが定義されている          | ✅ 成功        |
| `SELECT COUNT(*)` によりデータ件数が確認できる | ✅ 成功        |
| `RESERVATION` テーブルに予約情報がある       | ✅ 成功／未登録なら空 |
| 帳票ファイルが出力されている（任意）               | ✅ or 対処中    |

---

## 第10章 補足：テスト実行・帳票出力・注意点まとめ

本章では、SQLite 対応の ATRS アプリケーションを使ってテストを行う方法、帳票出力の確認方法、そして SQLite 特有の制約や留意事項を整理します。開発・検証作業を安定して行うためのナレッジとして活用してください。

---

### 10.1 JUnit テストの実行（Maven）

ATRS は一部ユニットテストや SQL スクリプトの整合性チェックを含んでおり、SQLite 対応版でもそれを Maven プロファイルを通じて実行できます。

#### 実行コマンド：

```bash
cd ~/workspace/atrs/atrs
mvn test -P integration-test-sqlite
```

#### 成功時の出力例：

```
-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Results:

Tests run: 10, Failures: 0, Errors: 0, Skipped: 0

[INFO] BUILD SUCCESS
```

> エラーが出る場合は、`target/surefire-reports/*.txt` を確認してください。

---

### 10.2 帳票出力（PDF）の動作確認

ATRS は予約履歴などの帳票を **PDF としてローカルディレクトリに出力**します。

#### 出力先の確認：

`atrs-infra.properties` で定義された `report.dir` の値を確認します（または `setenv.sh` 経由のシステムプロパティ）：

```properties
report.dir=/opt/tomcat/var/reports/reservation
```

#### 実行後の確認コマンド：

```bash
ls /opt/tomcat/var/reports/reservation
```

PDF ファイル（例：`R0000000001.pdf`）が出力されていれば成功です。

#### 表示確認：

```bash
evince /opt/tomcat/var/reports/reservation/R0000000001.pdf
```

> ビューアは `evince`, `okular`, `xdg-open` などを使用してください。

---

### 10.3 SQLite に関する注意点・制限事項

SQLite は軽量で扱いやすい反面、RDBMS としての機能制限や挙動差があります。以下の点に注意してください。

#### 10.3.1 トランザクションと並列アクセス

* SQLite は **ファイルベース**のため、複数スレッド・プロセスからの同時書き込みに弱いです。
* HikariCP のコネクションプール数は **1〜2 に制限**するのが安全です。

```properties
spring.datasource.hikari.maximum-pool-size=1
```

#### 10.3.2 SQL 文法の差異

* `CASCADE`, `SEQUENCE`, `DEFAULT now()` など PostgreSQL 特有の構文は **未対応または挙動が異なる**
* 必要に応じて SQL スクリプトを「アンローリング」またはリファクタリングしてください（第4章参照）

#### 10.3.3 データ型の柔軟さ

* SQLite は「型なし」に近いモデルを持つため、**型制約が緩く意図しないデータ混入**が起きやすいです。
* `CHECK` 制約などを定義しても一部ケースで効かないことがあります。

#### 10.3.4 外部キー制約

* SQLite では外部キー制約がデフォルトで無効です。
* 明示的に有効化するには SQL 実行前に次を実行：

```sql
PRAGMA foreign_keys = ON;
```

Maven や Spring での自動実行時はプロジェクトで明示的に設定しておくと安全です。

---

### 10.4 CI/CD 統合時のヒント

* SQLite を用いた **軽量なテスト環境**は、GitHub Actions などの CI にも組み込みやすい
* Maven の `-P integration-test-sqlite` を使うことで、スキーマ整備からビルド、テストまで一気通貫に可能

#### GitHub Actions 例（抜粋）：

```yaml
steps:
  - name: Setup Java
    uses: actions/setup-java@v3
    with:
      distribution: 'temurin'
      java-version: '21'

  - name: Run tests with SQLite
    run: mvn clean test -P integration-test-sqlite
```

---

### 10.5 この章のまとめ

| 観点         | 内容                                                |
| ---------- | ------------------------------------------------- |
| 単体テスト      | `mvn test -P integration-test-sqlite` にて実行        |
| 帳票出力       | `report.dir` に PDF ファイルが生成されているか確認                |
| SQLite の特性 | 型制約の緩さ、CASCADE 非対応、外部キー無効などの制限に注意                 |
| 同時アクセス制限   | コネクションプールサイズを制限 (`maximum-pool-size=1`)           |
| CI 連携      | SQLite により RDBMS 不要な軽量検証が可能。GitHub Actions 等と相性良好 |

---


以下に、**付録A「SQLite の更新／アンインストール方法」** を記述します。ソースビルドによってインストールされた SQLite を対象とし、最新版への更新や、不要になった場合の削除手順を網羅しています。

---

## 付録A：SQLite の更新／アンインストール方法

本付録では、**ソースからビルド・インストールされた SQLite** を対象に、以下の操作手順を解説します：

* 新しいバージョンへの更新（アップグレード）
* システムパスの切り替えと確認
* 完全なアンインストール

APT などのパッケージ管理ツールではなく、`/usr/local/` に手動インストールした SQLite を前提としています。

---

### A.1 SQLite のバージョン確認

まず、現在使用中の SQLite のバージョンを確認します：

```bash
which sqlite3
sqlite3 --version
```

出力例：

```
/usr/local/bin/sqlite3
3.41.2 2023-10-15 14:20:00 ...
```

> `/usr/local/bin/sqlite3` のように表示されていれば、手動ビルド版が有効です。`/usr/bin/sqlite3` の場合は Ubuntu の APT パッケージが優先されています。

---

### A.2 バージョン更新（再ビルドによるアップグレード）

SQLite の最新版を取得して、既存の手動ビルド環境を上書きする手順です。

#### A.2.1 ソースコードの取得

SQLite の公式サイトから最新版のソースコードをダウンロードします。バージョンは [公式ページ](https://www.sqlite.org/download.html) で確認できます。

```bash
cd /usr/local/src
sudo wget https://www.sqlite.org/2025/sqlite-autoconf-3420000.tar.gz
sudo tar zxvf sqlite-autoconf-3420000.tar.gz
cd sqlite-autoconf-3420000
```

#### A.2.2 ビルドとインストール

```bash
./configure --prefix=/usr/local
make -j$(nproc)
sudo make install
```

> 上書きインストールされるため、`/usr/local/bin/sqlite3` に最新版が反映されます。

#### A.2.3 再確認

```bash
sqlite3 --version
```

---

### A.3 パスの競合対処（Ubuntu 標準の sqlite3 と混在している場合）

Ubuntu には APT 経由で `/usr/bin/sqlite3` がすでに存在することがあります。優先されるバージョンは `PATH` 順に依存します。

#### A.3.1 ソースビルド版を優先したい場合：

シェル設定ファイル（例：`~/.bashrc`）に以下を追記：

```bash
export PATH=/usr/local/bin:$PATH
```

反映：

```bash
source ~/.bashrc
```

---

### A.4 SQLite のアンインストール（ソースビルド版）

ソースビルドした SQLite を削除するには、以下の手順を実行します。

#### A.4.1 ファイルの確認

インストールされているファイルの確認：

```bash
ls /usr/local/bin/sqlite3
ls /usr/local/include/sqlite3.h
ls /usr/local/lib/libsqlite3.*
```

#### A.4.2 削除コマンド

```bash
sudo rm -f /usr/local/bin/sqlite3
sudo rm -f /usr/local/include/sqlite3.h /usr/local/include/sqlite3ext.h
sudo rm -f /usr/local/lib/libsqlite3.*
```

#### A.4.3 ライブラリキャッシュの更新

```bash
sudo ldconfig
```

---

### A.5 APT パッケージを優先する場合（リカバリ手段）

APT で提供される SQLite を再度利用したい場合：

```bash
sudo apt install --reinstall sqlite3 libsqlite3-dev
```

パス優先度を `/usr/bin` に戻す：

```bash
sed -i '/\/usr\/local\/bin/d' ~/.bashrc
source ~/.bashrc
```

確認：

```bash
which sqlite3
sqlite3 --version
```

出力が `/usr/bin/sqlite3` になっていれば、APT 管理下に戻ったことを意味します。

---

### A.6 まとめ

| 操作種別        | 方法・備考                                               |
| ----------- | --------------------------------------------------- |
| 現在のバージョン確認  | `sqlite3 --version`／`which sqlite3`                 |
| アップグレード     | ソース再取得 → `./configure && make && sudo make install` |
| 削除（手動ビルドのみ） | `/usr/local/` 以下のバイナリ・ヘッダ・ライブラリを手動で削除               |
| APT 版に戻す    | `sudo apt install --reinstall sqlite3` で復旧          |
| PATH の調整    | `/usr/local/bin` を PATH 先頭に入れるか `.bashrc` で切り替える    |

---


## 付録B：プロキシ環境での Maven 設定

---

### B.1 前提条件と影響範囲

Maven は初回ビルド時、以下のようなリモートリポジトリへアクセスします：

* `https://repo.maven.apache.org/maven2/`（Maven Central）
* GitHub Packages や Spring Milestone レポジトリ等（プロファイル依存）

プロキシ環境では、これらの URL への直接アクセスが制限されるため、**プロキシサーバの中継設定**を `.m2/settings.xml` に明示する必要があります。

---

### B.2 設定ファイルの場所

Maven のグローバル設定ファイルは以下にあります：

```bash
~/.m2/settings.xml
```

このファイルが存在しない場合は新規作成してください：

```bash
mkdir -p ~/.m2
touch ~/.m2/settings.xml
```

---

### B.3 プロキシ設定の記述例

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                              https://maven.apache.org/xsd/settings-1.0.0.xsd">

  <proxies>
    <proxy>
      <id>corporate-proxy</id>
      <active>true</active>
      <protocol>http</protocol>
      <host>proxy.example.co.jp</host>
      <port>8080</port>
      <username>your-username</username> <!-- 任意 -->
      <password>your-password</password> <!-- 任意 -->
      <nonProxyHosts>localhost|127.0.0.1</nonProxyHosts>
    </proxy>
  </proxies>

</settings>
```

#### パラメータ補足：

| 項目                | 意味                                   |
| ----------------- | ------------------------------------ |
| `<id>`            | 識別子（任意名）                             |
| `<active>`        | `true` にすると有効                        |
| `<protocol>`      | `http` または `https`（プロキシ対応内容に応じて）     |
| `<host>`          | プロキシサーバのホスト名または IP アドレス              |
| `<port>`          | プロキシポート（例：8080、3128、8443 等）          |
| `<username>`      | 認証が必要な場合のユーザー名（無ければ省略）               |
| `<password>`      | 同上（セキュリティ上の理由で平文パスワードは極力避けること）       |
| `<nonProxyHosts>` | プロキシ経由しないホスト名をパイプ区切りで列挙（localhost 等） |

---

### B.4 複数プロキシ定義が必要な場合

環境によっては、社内／社外向けに異なるプロキシを使い分けるケースもありますが、**Maven は `active=true` のプロキシを 1 つしか有効化できません**。切り替えたい場合は `active` を手動で変更する必要があります。

---

### B.5 Proxy 確認方法

#### 依存解決のテスト：

```bash
mvn dependency:resolve
```

#### 実際のアクセス先ログ出力（`-X` オプション）：

```bash
mvn clean install -X
```

`CONNECT proxy.example.co.jp:8080` のようなログが確認できれば、プロキシ経由で接続できています。

---

### B.6 認証情報を安全に扱う方法（高度）

Maven の認証情報を安全に扱うためには、`settings.xml` にパスワードを書かず、**セキュリティ設定ファイル（`settings-security.xml`）と暗号化機能**を活用することが推奨されます。詳細は以下を参照してください：

* [Maven Password Encryption](https://maven.apache.org/guides/mini/guide-encryption.html)

---

### B.7 Maven Wrapper 使用時の注意点

ATRS プロジェクトでは Maven Wrapper（`mvnw`）を使用することも可能です。この場合も、ホームディレクトリの `.m2/settings.xml` は有効に機能します。Wrapper 用に設定を複製する必要はありません。

---

### B.8 よくあるトラブルと対応

| 現象                                  | 原因                               | 対応                                    |
| ----------------------------------- | -------------------------------- | ------------------------------------- |
| `Connection refused` や `Timeout`    | プロキシ未設定またはホスト名・ポート誤り             | `<host>` `<port>` 設定見直し               |
| `407 Proxy Authentication Required` | 認証が必要な環境で `<username>` 等の未設定     | `username`／`password` の追加             |
| 外部リポジトリ（GitHub Packages など）に接続不可    | `<nonProxyHosts>` に該当ドメインが入っている  | `*.github.com` 等が含まれていないか確認           |
| 設定が反映されない                           | `settings.xml` の XML 構文誤り、パスミスなど | `~/.m2/settings.xml` の正しい場所／構文チェックを行う |

---

### B.9 参考資料リンク

* [Maven Official Documentation - Settings Reference](https://maven.apache.org/settings.html)
* [Guide to Mirror Settings](https://maven.apache.org/guides/mini/guide-mirror-settings.html)
* [Proxy Configuration in Maven](https://maven.apache.org/guides/mini/guide-proxies.html)

---

この設定により、閉域ネットワーク環境や企業内開発環境でも ATRS の依存ライブラリ取得やビルドを問題なく行えるようになります。セキュリティポリシーに沿って適切に管理してください。


