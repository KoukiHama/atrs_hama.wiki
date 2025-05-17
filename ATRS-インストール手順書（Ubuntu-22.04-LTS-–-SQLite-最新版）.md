# 1. TL;DR

以下のチェックリストに沿って作業を進める。完了したらチェックを入れること。

- [ ] **SQLite 環境準備**  
- [ ] **アプリケーション設定変更（Spring / Tomcat / Maven）**  
- [ ] **SQL スクリプトの変換**  
- [ ] **SQL 一括実行＆エラー対処**  
- [ ] **動作確認とテスト**  
- [ ] **SQLite ネイティブインストール（ソースビルド）**  

---

# 2. SQLite 環境準備

SQLite はファイルベースの軽量データベース。以下で CLI と開発用ライブラリをインストールし、データファイルを用意する。

## 2.1 必要パッケージのインストール

```bash
sudo apt update
sudo apt install -y \
  sqlite3 \
  libsqlite3-dev
````

* `sqlite3`：CLI クライアント
* `libsqlite3-dev`：C ライブラリ（アプリやネイティブ拡張用）

## 2.2 データベースファイルの作成

```bash
mkdir -p ~/atrs/data
# 空のファイルを作成。最初の接続時に DB 定義が行われる
sqlite3 ~/atrs/data/atrs.db ".databases"
```

> **前提**
>
> * SQLite がインストール済み
> * 書き込み可能なディレクトリに `atrs.db` を配置
> * ディレクトリパスは後続の設定参照

---

# 3. アプリケーション設定変更

Spring/Tomcat/Maven それぞれの設定を SQLite 用に切り替える。

---

## 3.1 Spring プロパティ

**対象ファイル**
`atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties`

```diff
--- a/atrs-infra.properties
+++ b/atrs-infra.properties
@@ -1,7 +1,8 @@
-database=POSTGRESQL
+database=SQLITE

-# JDBC URL for PostgreSQL
-database.url=jdbc:postgresql://localhost:5432/atrs
-# credentials etc.
+# JDBC URL for SQLite (ファイルパスは環境に合わせて絶対パス指定)
+database.url=jdbc:sqlite:/home/youruser/atrs/data/atrs.db

-# driver, username, password, ...
+database.driverClassName=org.sqlite.JDBC
+# SQLite はユーザー/パスワード不要
+database.username=
+database.password=
```

* **database**：`SQLITE` を指定
* **database.url**：`jdbc:sqlite:/.../atrs.db`
* **driverClassName**：`org.sqlite.JDBC`
* **username/password**：空欄で可

---

## 3.2 Tomcat JNDI リソース

**対象ファイル例**
`$CATALINA_HOME/conf/Catalina/localhost/atrs.xml`

```diff
--- a/atrs.xml
+++ b/atrs.xml
@@ -3,7 +3,9 @@
   <Context>
     <Resource
         name="jdbc/AtrsDS"
-        driverClassName="org.postgresql.Driver"
+        driverClassName="org.sqlite.JDBC"
+        url="jdbc:sqlite:/home/youruser/atrs/data/atrs.db"
+        factory="org.apache.tomcat.jdbc.pool.DataSourceFactory"
+        defaultAutoCommit="true"
         type="javax.sql.DataSource"
         initialSize="1"
         maxActive="10" />
```

* **driverClassName**：`org.sqlite.JDBC`
* **url**：SQLite のファイルパス
* **factory**：Tomcat JDBC プール用

---

## 3.3 Maven POM プロファイル

**対象ファイル**
`atrs-initdb/pom.xml`

```diff
--- a/pom.xml
+++ b/pom.xml
@@ -40,7 +40,7 @@
 <profiles>
   <profile>
-    <id>integration-test-mysql</id>
+    <id>integration-test-sqlite</id>
     <activation><activeByDefault>true</activeByDefault></activation>
     <properties>
-      <db.basedir>src/sqls/integration-test-mysql</db.basedir>
+      <db.basedir>src/sqls/integration-test-sqlite</db.basedir>
       <db.url>jdbc:sqlite:${project.basedir}/atrs/data/atrs.db</db.url>
       <db.driver>org.sqlite.JDBC</db.driver>
       <db.groupId>org.xerial</db.groupId>
@@ -48,8 +48,9 @@
       <db.artifactId>sqlite-jdbc</db.artifactId>
       <db.version>3.40.1.0</db.version>
       <db.username></db.username>
-      <db.password></db.password>
+      <db.password></db.password>
       <db.encoding>UTF-8</db.encoding>
+      <db.delimiterType>row</db.delimiterType>
     </properties>
   </profile>
 </profiles>

 <dependencies>
   <dependency>
     <groupId>${db.groupId}</groupId>
     <artifactId>${db.artifactId}</artifactId>
     <version>${db.version}</version>
   </dependency>
   <!-- sql-maven-plugin の設定はそのまま -->
 </dependencies>
```

* **id**：`integration-test-sqlite`
* **db.basedir**：`src/sqls/integration-test-sqlite`
* **db.url**：`jdbc:sqlite:.../atrs.db`
* **JDBC ドライバ依存**：`org.xerial:sqlite-jdbc:3.40.1.0`

---

# 4. SQL スクリプトの変換

PostgreSQL 前提のスクリプトを SQLite 文法に合わせて置換する。

---

## 4.1 テーブル削除スクリプト

**対象**
`src/sqls/integration-test-sqlite/00000_drop_all_tables.sql`

```diff
--- a/00000_drop_all_tables.sql
+++ b/00000_drop_all_tables.sql
@@
-DROP TABLE IF EXISTS MEMBER_LOGIN CASCADE;
+DROP TABLE IF EXISTS MEMBER_LOGIN;
-DROP TABLE IF EXISTS MEMBER CASCADE;
+DROP TABLE IF EXISTS MEMBER;
-- 他の DROP 文も同様に CASCADE を削除
```

* **SQLite**：`CASCADE` は構文エラー。削除
* **IF EXISTS**：再実行安全

---

## 4.2 テーブル作成スクリプト

**対象**
`src/sqls/integration-test-sqlite/00100_create_all_tables.sql`

```diff
--- a/00100_create_all_tables.sql
+++ b/00100_create_all_tables.sql
@@
-- PostgreSQL のシーケンス定義は全削除
-CREATE SEQUENCE SQ_MEMBER_1 START 1;
-
-CREATE TABLE MEMBER (
-  CUSTOMER_NO SERIAL PRIMARY KEY,
+CREATE TABLE MEMBER (
+  CUSTOMER_NO INTEGER PRIMARY KEY AUTOINCREMENT,
   MEMBER_NAME VARCHAR(100) NOT NULL,
   …
 );
-- ENGINE / CHARSET 指定は不要（SQLite は単一ファイル）
```

* **SERIAL → INTEGER PRIMARY KEY AUTOINCREMENT**
* **シーケンス → 不要**
* **ストレージ指定 → 不要**

---

## 4.3 データ投入スクリプト（INSERT 系）

| ファイル                              | 変更要否 | 詳細                                   |
| --------------------------------- | ---- | ------------------------------------ |
| 00200\_insert\_fixed\_value.sql   | ×    | 固定値 INSERT のみ                        |
| 00210\_insert\_route.sql          | ×    | 固定値 INSERT のみ                        |
| 00220\_insert\_flight\_master.sql | ×    | 固定値 INSERT のみ                        |
| 00230\_insert\_member.sql         | ○    | `localtimestamp`→`CURRENT_TIMESTAMP` |

```diff
--- a/00230_insert_member.sql
+++ b/00230_insert_member.sql
@@
-INSERT INTO MEMBER_LOGIN (..., localtimestamp, FALSE);
+INSERT INTO MEMBER_LOGIN (..., CURRENT_TIMESTAMP, 0);
```

* `CURRENT_TIMESTAMP`：SQLite の現在日時
* Boolean→`0`/`1` 表示に置換

---

## 4.4 ループ／関数スクリプトの「アンローリング」

SQLite はストアドプロシージャ非対応のため、動的ループを手動で展開するか、テストコード側で実行する。

例：`00240_insert_peak_time.sql` の場合 2 年分を固定展開

```sql
INSERT INTO PEAK_TIME
  (PEAK_TIME_CD, PEAK_START_DATE, PEAK_END_DATE, MULTIPLICATION_RATIO)
VALUES
  ('PT2023', '2023-03-19', '2023-03-25', 125),
  ('PT2024', '2024-03-19', '2024-03-25', 125);
```

* **動的ループ部分**は SQL ではなくアプリまたは単純リストに置換

---

# 5. SQL 一括実行＆エラー対処

---

## 5.1 実行コマンド

```bash
cd atrs-initdb
mvn clean sql:execute -P integration-test-sqlite
```

* `integration-test-sqlite` プロファイル指定
* エラー行は `grep '\[ERROR\]' migrate.log` で抽出

---

## 5.2 よくあるエラーと対処

| 種類         | 原因                       | 対処                                                  |
| ---------- | ------------------------ | --------------------------------------------------- |
| 文法エラー      | 残った `CASCADE` や `SERIAL` | スクリプトを上書き                                           |
| 主キー重複      | AUTOINCREMENT の定義ミス      | `INTEGER PRIMARY KEY AUTOINCREMENT` を確認             |
| 接続エラー      | JDBC URL が誤り             | `sqlite:` URL、ファイルパスを再確認                            |
| ファイルロックエラー | 同時アクセスで DB ファイルがロック      | `spring.datasource.hikari.maximum-pool-size=1` など制限 |

---

# 6. 動作確認とテスト

---

## 6.1 スキーマ＆データ確認

```bash
sqlite3 ~/atrs/data/atrs.db ".tables"
sqlite3 ~/atrs/data/atrs.db "SELECT COUNT(*) FROM MEMBER;"
```

---

## 6.2 アプリケーション起動

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=sqlite
```

* 起動ログに「Connected to SQLite」などを確認
* `http://localhost:8080/atrs/` で UI 操作テスト

---

## 6.3 自動テスト

```bash
mvn test -P integration-test-sqlite
```

* テストが全件成功すれば完了

---

# 7. 付録：SQLite ネイティブインストール（ソースビルド）

SQLite 最新安定版をソースからビルド＆インストールする手順。

---

## 7.1 ソース取得

```bash
cd /usr/local/src
sudo wget https://www.sqlite.org/2025/sqlite-autoconf-3410200.tar.gz
sudo tar zxvf sqlite-autoconf-3410200.tar.gz
cd sqlite-autoconf-3410200
```

* バージョン番号は公式サイトの最新に合わせる

---

## 7.2 ビルド＆インストール

```bash
./configure --prefix=/usr/local
make -j$(nproc)
sudo make install
```

* `--prefix`：インストール先
* `-j$(nproc)`：並列ビルド

---

## 7.3 バージョン確認

```bash
sqlite3 --version
```

* `3.x.x` 系の最新が表示されれば成功

---


