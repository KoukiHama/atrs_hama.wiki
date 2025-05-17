# 1. TL;DR

以下のチェックリストに沿って作業を進める。

- [ ] **MySQL データベース準備**  
- [ ] **アプリケーション設定変更（Spring / Tomcat / Maven）**  
- [ ] **SQL スクリプトの変換**  
- [ ] **SQL 一括実行＆エラー対処**  
- [ ] **動作確認とテスト**  
- [ ] **MySQL ネイティブインストール（ソースビルド）**  

---

# 2. MySQL データベース準備

ATRS 用データベースと接続ユーザーを再実行安全なコマンドで作成する。

```sql
-- 2.1 データベース作成
CREATE DATABASE IF NOT EXISTS atrs
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_general_ci;

-- 2.2 接続用ユーザー作成
CREATE USER IF NOT EXISTS 'root'@'%' IDENTIFIED BY 'root';

-- 2.3 権限付与
GRANT ALL PRIVILEGES ON atrs.* TO 'root'@'%';

-- 2.4 権限反映
FLUSH PRIVILEGES;
````

| コマンド                             | 意図           | 注意点              |
| -------------------------------- | ------------ | ---------------- |
| `CREATE DATABASE IF NOT EXISTS`  | DB が既存ならスキップ | `utf8mb4` で絵文字対応 |
| `CREATE USER IF NOT EXISTS`      | ユーザー未作成時のみ   | 認証プラグインに注意       |
| `GRANT ALL PRIVILEGES ON atrs.*` | 全権限付与        | 本番は最小権限に制限       |
| `FLUSH PRIVILEGES`               | 即時反映         | 省略すると権限反映されない    |

---

# 3. アプリケーション設定変更

Spring → Tomcat → Maven の順で MySQL 用に切り替える。

---

## 3.1 Spring プロパティ

**対象ファイル**
`atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties`

```diff
--- a/atrs-infra.properties
+++ b/atrs-infra.properties
@@ -1,7 +1,7 @@
-database=POSTGRESQL
+database=MYSQL

-database.url=jdbc:postgresql://localhost:5432/atrs
+database.url=jdbc:mysql://localhost:3306/atrs?useSSL=false&serverTimezone=UTC&characterEncoding=UTF-8

-database.username=postgres
+database.username=root
@@ -9,5 +9,5 @@
-database.password=postgres
+database.password=root

-database.driverClassName=org.postgresql.Driver
+database.driverClassName=com.mysql.cj.jdbc.Driver
```

* **意図**: Spring が組み立てる DataSource を MySQL 用に切り替え
* **注意**: `&` → `&amp;` の自動変換に要注意

---

## 3.2 Tomcat JNDI リソース

**対象ファイル例**
`$CATALINA_HOME/conf/Catalina/localhost/atrs.xml`

```diff
--- a/atrs.xml
+++ b/atrs.xml
@@ -3,9 +3,9 @@
   <Resource
       name="jdbc/AtrsDS"
-      driverClassName="org.postgresql.Driver"
+      driverClassName="com.mysql.cj.jdbc.Driver"
-      url="jdbc:postgresql://dbhost:5432/atrs"
+      url="jdbc:mysql://dbhost:3306/atrs?useSSL=false&amp;serverTimezone=UTC&amp;characterEncoding=UTF-8"
-      username="postgres"
-      password="postgres"
+      username="root"
+      password="root"
       type="javax.sql.DataSource"
       initialSize="10"
       maxIdle="20"
```

* **意図**: Tomcat が JNDI で取得する DataSource を MySQL 用に更新
* **注意**: 編集後に `systemctl restart tomcat` を忘れずに

---

## 3.3 Maven POM プロファイル

**対象ファイル**
`atrs-initdb/pom.xml`

```diff
--- a/pom.xml
+++ b/pom.xml
@@ -45,7 +45,7 @@
-  <id>integration-test-postgres</id>
+  <id>integration-test-mysql</id>
@@ -52,7 +52,7 @@
-     <db.basedir>${project.basedir}/src/sqls/integration-test-postgres</db.basedir>
+     <db.basedir>${project.basedir}/src/sqls/integration-test-mysql</db.basedir>
@@ -54,7 +54,7 @@
-     <db.url>jdbc:postgresql://127.0.0.1:5432/atrs</db.url>
+     <db.url>jdbc:mysql://127.0.0.1:3306/atrs?useSSL=false&amp;serverTimezone=UTC&amp;characterEncoding=UTF-8</db.url>
@@ -55,7 +55,7 @@
-     <db.username>postgres</db.username>
+     <db.username>root</db.username>
@@ -56,7 +56,7 @@
-     <db.password>postgres</db.password>
+     <db.password>root</db.password>
@@ -57,7 +57,7 @@
-     <db.driver>org.postgresql.Driver</db.driver>
+     <db.driver>com.mysql.cj.jdbc.Driver</db.driver>
@@ -58,9 +58,9 @@
-     <db.groupId>org.postgresql</db.groupId>
-     <db.artifactId>postgresql</db.artifactId>
-     <db.version>${postgresql.version}</db.version>
+     <db.groupId>com.mysql</db.groupId>
+     <db.artifactId>mysql-connector-j</db.artifactId>
+     <db.version>8.0.33</db.version>
```

* **意図**: `sql-maven-plugin` プロファイルを MySQL 用に切り替え
* **注意**: 実行時は `-P integration-test-mysql` を指定

---

# 4. SQL スクリプトの変換

`integration-test-postgres` → `integration-test-mysql` フォルダ名もリネーム済みを前提。

---

## 4.1 テーブル削除スクリプト

**対象**
`…/integration-test-mysql/00000_drop_all_tables.sql`

```diff
--- a/00000_drop_all_tables.sql
+++ b/00000_drop_all_tables.sql
@@
-DROP TABLE IF EXISTS MEMBER_LOGIN CASCADE;
+DROP TABLE IF EXISTS MEMBER_LOGIN;
-DROP TABLE IF EXISTS MEMBER CASCADE;
+DROP TABLE IF EXISTS MEMBER;
```

* **意図**: MySQL は `CASCADE` を無視するため削除
* **注意**: 外部キー制約は別途無効化 or 削除順序で対応

---

## 4.2 テーブル作成スクリプト

**対象**
`…/integration-test-mysql/00100_create_all_tables.sql`

```diff
--- a/00100_create_all_tables.sql
+++ b/00100_create_all_tables.sql
@@ CREATE TABLE RESERVE_FLIGHT (
-  RESERVE_FLIGHT_NO INT NOT NULL,
+  RESERVE_FLIGHT_NO INT NOT NULL AUTO_INCREMENT,
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 全ての CREATE SEQUENCE 文を削除
```

* **意図**: PostgreSQL のシーケンス → MySQL の `AUTO_INCREMENT`
* **注意**: InnoDB 以外では外部キーが無効

---

## 4.3 データ投入スクリプト（INSERT 系）

| ファイル                              | 変更要否 | 備考                         |
| --------------------------------- | ---- | -------------------------- |
| 00200\_insert\_fixed\_value.sql   | ×    | 固定値 INSERT のみ              |
| 00210\_insert\_route.sql          | ×    | 固定値 INSERT のみ              |
| 00220\_insert\_flight\_master.sql | ×    | 固定値 INSERT のみ              |
| 00230\_insert\_member.sql         | ○    | `localtimestamp` → `NOW()` |

```diff
--- a/00230_insert_member.sql
+++ b/00230_insert_member.sql
@@
- INSERT INTO MEMBER_LOGIN (..., localtimestamp, FALSE);
+ INSERT INTO MEMBER_LOGIN (..., NOW(), FALSE);
```

* **意図**: MySQL の現在時刻取得関数に合わせる

---

## 4.4 ストアドプロシージャ化が必要なスクリプト

### 4.4.1 `00240_insert_peak_time.sql`

```sql
DELIMITER $$
CREATE PROCEDURE C_PEAK_TIME()
BEGIN
  DECLARE i INT DEFAULT 0;
  DECLARE yr INT DEFAULT YEAR(CURRENT_TIMESTAMP());
  WHILE i < 2 DO
    INSERT INTO PEAK_TIME
      (PEAK_TIME_CD, PEAK_START_DATE, PEAK_END_DATE, MULTIPLICATION_RATIO)
    VALUES
      (CONCAT('PT', yr),
       STR_TO_DATE(CONCAT(yr,'/03/19'), '%Y/%m/%d'),
       STR_TO_DATE(CONCAT(yr,'/03/25'), '%Y/%m/%d'),
       125);
    SET yr = YEAR(DATE_ADD(CONCAT(yr,'-01-01'), INTERVAL 1 YEAR));
    SET i = i + 1;
  END WHILE;
END$$
DELIMITER ;

CALL C_PEAK_TIME();
DROP PROCEDURE C_PEAK_TIME();
```

### 4.4.2 `00250_insert_flight.sql`

上記同様に `current_date`→`CURRENT_DATE()`、`+1`→`DATE_ADD(... INTERVAL 1 DAY)`、`CREATE PROCEDURE C_FLIGHT()` 化

---

# 5. SQL 実行とエラー対処

---

## 5.1 実行＆ログ確認

```bash
cd atrs-initdb
mvn clean sql:execute -P integration-test-mysql 2>&1 | tee migrate.log
grep '\[ERROR\]' migrate.log
```

* **`BUILD SUCCESS`** が出れば正常終了
* **\[ERROR]** 行を要調査

---

## 5.2 外部キー制約チェックの一時無効化

```sql
SET FOREIGN_KEY_CHECKS = 0;
-- Maven 実行 or 手動投入
SET FOREIGN_KEY_CHECKS = 1;
```

* **意図**: 依存制約エラーを回避
* **注意**: 最後に必ず `= 1` に戻す

---

# 6. 動作確認とテスト

---

## 6.1 スキーマ＆データ確認

* `SHOW TABLES;`
* `SELECT COUNT(*) FROM MEMBER;` など

---

## 6.2 ビルド＆デプロイ

```bash
mvn clean package -DskipTests
cp target/atrs.war $CATALINA_HOME/webapps/
systemctl restart tomcat10
```

---

## 6.3 UI 操作テスト

1. 会員登録→ログイン
2. 空席照会→予約
3. DB レコード追加を確認

---

## 6.4 自動テスト

```bash
mvn test
```

* **全テスト成功** を確認

---

## 6.5 ログ・プロセス状況

* MySQL: `SHOW PROCESSLIST;`
* Tomcat: `tail -n100 catalina.out | grep -i exception`

---

# 7. 付録：MySQL ネイティブインストール（ソースビルド）

Ubuntu 22.04 で MySQL 8.0.33 をソースからビルド・インストールする手順。

---

## 7.1 必要パッケージインストール

```bash
sudo apt update
sudo apt install -y \
  build-essential cmake libncurses5-dev libssl-dev bison zlib1g-dev \
  openjdk-17-jdk maven git tomcat10
```

---

## 7.2 ソース取得→ビルド→インストール

```bash
cd /usr/local/src
wget https://dev.mysql.com/get/Downloads/MySQL-8.0/mysql-8.0.33.tar.gz
tar zxvf mysql-8.0.33.tar.gz
cd mysql-8.0.33
mkdir build && cd build
cmake .. \
  -DCMAKE_INSTALL_PREFIX=/usr/local/mysql \
  -DWITH_SSL=system \
  -DWITH_ZLIB=system \
  -DMYSQL_UNIX_ADDR=/var/run/mysqld/mysqld.sock
make -j$(nproc)
sudo make install
```

---

## 7.3 ディレクトリ・ユーザー設定

```bash
sudo groupadd mysql    || true
sudo useradd -r -g mysql mysql || true
sudo mkdir -p /usr/local/mysql/data /var/run/mysqld
sudo chown -R mysql:mysql /usr/local/mysql /var/run/mysqld
```

---

## 7.4 初期化

```bash
sudo /usr/local/mysql/bin/mysqld \
  --initialize-insecure \
  --user=mysql \
  --basedir=/usr/local/mysql \
  --datadir=/usr/local/mysql/data
```

---

## 7.5 サービス登録＆起動

```bash
sudo cp /usr/local/mysql/support-files/mysql.server /etc/init.d/mysql
sudo systemctl daemon-reload
sudo systemctl enable mysql
sudo systemctl start mysql
```

---

以上。これで「ATRS を Ubuntu→MySQL（ソースビルド）環境で初期構築」から「デプロイ＆動作確認」まで一貫して完了する。
