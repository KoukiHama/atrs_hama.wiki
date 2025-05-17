# 1. TL;DR

以下のチェックリストに沿って作業を進める。

- [ ] **MySQL データベース準備**  
- [ ] **アプリケーション設定変更（Spring / Tomcat / Maven）**  
- [ ] **SQL スクリプトの変換**  
- [ ] **SQL 一括実行＆エラー対処**  
- [ ] **動作確認とテスト**  


---

# 2. MySQL データベース準備


**前提条件**  
- MySQL がインストール済みであること  
  - 未インストールの場合は→[7. MySQL ネイティブインストール](https://github.com/KoukiHama/atrs_hama/wiki/ATRS-%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%89%8B%E9%A0%86%E6%9B%B8%EF%BC%88Ubuntu-22.04-LTS---MySQL-8.x%EF%BC%89#7-%E4%BB%98%E9%8C%B2mysql-%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%93%E3%83%AB%E3%83%89)へ  

**目的**  
- ATRS が利用するデータベース「atrs」を作成する  
- 接続用ユーザー（root@%）を作成し権限を付与する  

**手順概要**  
1. データベース作成  
2. ユーザー作成  
3. 権限付与  
4. 権限反映  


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

ATRS の初期化用 SQL は PostgreSQL 前提で書かれているため、MySQL でそのまま動かすには文法や構文を置き換える必要がある。ここでは以下の４種類のスクリプトを、順を追って変更する方法を解説する。

1. **テーブル削除スクリプト** (`00000_drop_all_tables.sql`)
2. **テーブル作成スクリプト** (`00100_create_all_tables.sql`)
3. **データ投入スクリプト**（INSERT 系）
4. **ループ／関数スクリプト**（ピーク時期登録・フライト投入）

---

## 4.1 テーブル削除スクリプト

### 変更対象ファイル

```
atrs-initdb/src/sqls/integration-test-mysql/00000_drop_all_tables.sql
```

### 変更前の例

```sql
-- PostgreSQL版
DROP TABLE IF EXISTS MEMBER_LOGIN CASCADE;
DROP TABLE IF EXISTS MEMBER CASCADE;
...
```

### 変更後の例

```sql
-- MySQL版
DROP TABLE IF EXISTS MEMBER_LOGIN;
DROP TABLE IF EXISTS MEMBER;
...
```

### 変更ポイント・目的

* **CASCADE**

  * PostgreSQL では依存オブジェクト（外部キー制約など）も一括削除
  * MySQL では構文として認識されずエラーのもとになる
* **IF EXISTS**

  * 何度実行しても「テーブルなし＝スキップ」で安全

### 具体的手順

1. 全行を検索：`CASCADE;`
2. `CASCADE` という単語を削除
3. 各 `DROP TABLE` 行に `IF EXISTS` が付いていることを確認
4. 保存後、MySQL CLI や `mvn sql:execute` で文法チェック

### 注意点

* 外部キー依存による「子テーブルが残っているため DROP TABLE が失敗」する場合は、

  * 事前に `SET FOREIGN_KEY_CHECKS = 0;` を実行
  * もしくは、子→親の順序で DROP を並べる

---

## 4.2 テーブル作成スクリプト

### 変更対象ファイル

```
atrs-initdb/src/sqls/integration-test-mysql/00100_create_all_tables.sql
```

### 変更前の例

```sql
-- PostgreSQL版
CREATE SEQUENCE SQ_MEMBER_1 START 1;
CREATE TABLE MEMBER (
  CUSTOMER_NO SERIAL PRIMARY KEY,
  ...
);
```

### 変更後の例

```sql
-- MySQL版
CREATE TABLE MEMBER (
  CUSTOMER_NO INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  ...
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 変更ポイント・目的

1. **シーケンス（`CREATE SEQUENCE`）の削除**

   * MySQL はシーケンス機能なし
2. **`SERIAL` → `AUTO_INCREMENT`**

   * PostgreSQL の `SERIAL` 型は MySQL では使えない
3. **ストレージエンジンと文字セット指定**

   * InnoDB で外部キー制約をサポート
   * `utf8mb4` で多バイト文字・絵文字対応

### 具体的手順

1. ファイル冒頭〜中盤にある `CREATE SEQUENCE` 文をすべて削除
2. 各テーブルの主キー列定義を探す

   * 例：`CUSTOMER_NO SERIAL` → `CUSTOMER_NO INT NOT NULL AUTO_INCREMENT`
3. テーブル定義の最後に以下を追加

   ```sql
   ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
   ```
4. 保存後、MySQL CLI 上で `DESCRIBE MEMBER;` などで確認

### 注意点

* `AUTO_INCREMENT` は「NOT NULL」かつ「PRIMARY KEY」または「UNIQUE」制約が必要
* 他テーブルから外部キーを張る場合は、InnoDB エンジン設定を忘れない

---

## 4.3 データ投入スクリプト（INSERT 系）

### 対象ファイル

* `00200_insert_fixed_value.sql`
* `00210_insert_route.sql`
* `00220_insert_flight_master.sql`
* `00230_insert_member.sql`

### 変更前・変更後の比較

ほとんどは変更不要。唯一、`00230_insert_member.sql` だけ以下のように置き換える。

```diff
--- a/00230_insert_member.sql
+++ b/00230_insert_member.sql
@@
- INSERT INTO MEMBER_LOGIN (..., localtimestamp, FALSE);
+ INSERT INTO MEMBER_LOGIN (..., NOW(), FALSE);
```

### 変更ポイント・目的

* **`localtimestamp` → `NOW()`**

  * MySQL で現在日時を取得する関数
* **Boolean リテラル**

  * `FALSE` は MySQL でもそのまま利用可

### 具体的手順

1. `grep -R "localtimestamp" -n .` で行番号を特定
2. 上記 diff のとおり `NOW()` へ置換
3. 他の INSERT ファイルに同様の関数利用がないか確認

---

## 4.4 ループ／関数スクリプトのプロシージャ化

### 対象ファイル

* `00240_insert_peak_time.sql`
* `00250_insert_flight.sql`

### 変更前の例（PostgreSQL）

```sql
-- PL/pgSQL 関数
CREATE FUNCTION C_FLIGHT() RETURNS VOID AS $$
BEGIN
  FOR i IN 0..6 LOOP
    INSERT INTO FLIGHT(...);
  END LOOP;
END;
$$ LANGUAGE plpgsql;
SELECT C_FLIGHT();
```

### 変更後の例（MySQL）

```sql
DELIMITER $$
CREATE PROCEDURE C_FLIGHT()
BEGIN
  DECLARE i INT DEFAULT 0;
  WHILE i < 7 DO
    INSERT INTO FLIGHT(...);
    SET i = i + 1;
  END WHILE;
END$$
DELIMITER ;

CALL C_FLIGHT();
DROP PROCEDURE C_FLIGHT;
```

### 変更ポイント・目的

1. **`CREATE FUNCTION … LANGUAGE plpgsql` → `CREATE PROCEDURE`**
2. **`FOR` ループ → `WHILE` ループ**
3. **`current_date` → `CURRENT_DATE()`**
4. **文字列連結：`||` → `CONCAT()`**

### 具体的手順

1. ファイル内の `CREATE FUNCTION` ～ `$$ LANGUAGE plpgsql;` を全削除
2. `DELIMITER $$` 〜 `END$$` でプロシージャ定義を追加
3. `FOR` → `WHILE`、`||` → `CONCAT()`、`current_date` → `CURRENT_DATE()` をすべて置換
4. ファイル末尾に `CALL …;` と `DROP PROCEDURE …;` を追加

### 注意点

* Maven の `sql-maven-plugin` はデフォルトで `;` を区切りとするため、

  * `delimiter` オプションを `$$` に設定するか
  * 手動投入では MySQL CLI から実行

---

# 5. SQL 実行とエラー対処

PostgreSQL 版から変換した SQL スクリプトを MySQL 上で一括実行し、万一のエラー発生時に速やかに原因を特定・対処する手順を示す。

---

## 5.1 実行コマンド

```bash
cd atrs-initdb
mvn clean sql:execute -P integration-test-mysql
````

* **`clean`**
  既存の `target/` 以下成果物を削除し、前回実行の残留定義をクリア
* **`sql:execute`**
  `sql-maven-plugin` が以下の順序でスクリプトを実行

  1. `00000_drop_all_tables.sql`
  2. `00100_create_all_tables.sql`
  3. `00200_…` ～ `00250_…` まで
* **`-P integration-test-mysql`**
  MySQL 用プロファイル（接続情報・スクリプトフォルダ）を明示的に指定

---

## 5.2 ログ確認とフィルタリング

1. **ログ全体をファイルに保存**

   ```bash
   mvn clean sql:execute -P integration-test-mysql 2>&1 | tee migrate.log
   ```
2. **エラー行だけ抽出**

   ```bash
   grep '\[ERROR\]' migrate.log
   ```
3. **成功判定**

   * 最終行に `BUILD SUCCESS` があればスクリプトはすべて正常終了
   * 逆に `BUILD FAILURE` や `exit status` が出ていれば要調査

---

## 5.3 よくあるエラーと対処

| エラー種類              | 原因                                           | 対処例                                                                 |
| ------------------ | -------------------------------------------- | ------------------------------------------------------------------- |
| ① 文法エラー            | 変換漏れ：`CASCADE` が残存、`CREATE SEQUENCE` 文の未削除など | エラーログのファイル名・行番号を確認し、該当 SQL を修正 → 再実行                                |
| ② 主キー重複（Duplicate） | `AUTO_INCREMENT` 未設定、再実行時に残データがある            | DDL スクリプトで `AUTO_INCREMENT` を付与／残レコードを削除                            |
| ③ 外部キー制約違反         | 子テーブル削除前に親テーブルが消されようとした                      | セクション5.4の手順で制約チェックを一時オフ or DROP順序を子→親に変更                            |
| ④ 接続エラー            | プロファイル設定ミス：JDBC URL／認証情報が不正                  | `atrs-infra.properties` の `database.url`、`username`、`password` を再確認 |
| ⑤ タイムアウト           | 大量データ INSERT 時のスロークエリ                        | `SET SESSION wait_timeout` の延長、またはスクリプトを分割して少量ずつ実行                  |

---

## 5.4 外部キー制約チェックの一時無効化

DDL 実行時の依存制約エラーを防ぐため、以下を実行。

```sql
-- MySQL コンソールまたは SQL スクリプト冒頭で
SET FOREIGN_KEY_CHECKS = 0;

-- ここで mvn sql:execute を実行してもよい
-- あるいは 00000_*.sql の先頭にこの一行を追加

-- スクリプト実行後
SET FOREIGN_KEY_CHECKS = 1;
```

* **意図**
  外部キー制約チェックをオフにすることで、親子テーブルの削除／作成順序に依存せずスムーズに適用
* **注意**

  * 必ず最後に `= 1` に戻す
  * チェックオフ中はデータ不整合が生じうるため、本番環境では慎重に利用

---

## 5.5 再実行安全性とロールバック

* **再実行安全性**

  * すべての `CREATE`／`DROP` に `IF EXISTS`／`IF NOT EXISTS` を付与
  * 何度実行しても同じ結果になることを確認

* **ロールバック計画**

  * 途中失敗時は、以下コマンドでスキーマをまっさらな状態に戻せる

    ```bash
    cd atrs-initdb
    mvn clean sql:execute -P integration-test-mysql
    ```

    （再実行安全性が担保されていれば初期状態に復帰）
  * 重要な本番環境では、事前にダンプ取得・手動ロールバック手順を別途整備すること

---

# 6. 動作確認とテスト

SQL スクリプト適用後およびアプリケーションデプロイ後に、ATRS が MySQL 上で正しく動作していることを確認する手順を示す。

---

## 6.1 スキーマ＆テストデータ投入確認

1. **SQL 実行結果の最終判定**  

   ```bash
   cd atrs-initdb
   mvn clean sql:execute -P integration-test-mysql
　　```

* `BUILD SUCCESS` が出力されることを確認
* `migrate.log` に `[ERROR]` が含まれていないことを grep でチェック

2. **テーブル一覧の確認**

   ```sql
   mysql -u root -p -e "USE atrs; SHOW TABLES;"
   ```

   * `MEMBER`, `MEMBER_LOGIN`, `FLIGHT`, `PEAK_TIME`, … が全て存在
3. **データ件数の確認**

   ```sql
   mysql -u root -p -e "USE atrs; SELECT table_name, COUNT(*) FROM information_schema.tables t JOIN atrs.${table_name} GROUP BY table_name;"
   ```

   * 主なテーブルの件数が投入スクリプト通りであること

---

## 6.2 アプリケーションビルド＆デプロイ

1. **アプリケーションビルド**

   ```bash
   cd <プロジェクトルート>
   mvn clean package -DskipTests
   ```

   * 成功後、`target/atrs.war` が生成される
2. **Tomcat へのデプロイ**

   ```bash
   sudo systemctl stop tomcat10
   sudo rm -f /var/lib/tomcat10/webapps/atrs*
   sudo cp target/atrs.war /var/lib/tomcat10/webapps/atrs.war
   sudo systemctl start tomcat10
   ```

   * `catalina.out` ログにエラーが出ていないか確認

   ```bash
   sudo tail -n 50 /var/log/tomcat10/catalina.out
   ```

3. **JNDI DataSource 接続確認**

   * Tomcat 管理画面（`/manager/html`）で DataSource 情報を表示し、ステータスが `OK` であること

---

## 6.3 UI 操作テスト

ブラウザから主要機能を手動で操作し、期待どおり動作するか確認。

1. **会員登録**

   * `/atrs/member/register` にアクセス、フォーム入力→登録完了メッセージ
2. **ログイン**

   * `/atrs/login` で先ほどのユーザーでログイン、ユーザー名が画面に表示
3. **空席照会**

   * `/atrs/search` で日付・路線を指定→結果リストが表示
4. **予約手続き**

   * 検索結果から便を選択→予約確認→確定→成功メッセージ
5. **DB 反映確認**

   ```sql
   mysql -u root -p -e "USE atrs; SELECT * FROM RESERVATION WHERE CUSTOMER_NO = '<登録した顧客番号>';"
   ```

---

## 6.4 自動テスト実行

1. **ユニットテスト／統合テスト**

   ```bash
   mvn test
   ```

   * 全てのテストが `SUCCESS` になること
2. **テストプロファイル確認**

   * `spring.profiles.active` が `mysql` プロファイルになっているか
   * JDBC URL·ユーザー情報がテスト実行時にも正しく読み取られているか

---

## 6.5 ログ・プロセス状況の最終チェック

1. **MySQL 側**

   ```sql
   SHOW PROCESSLIST;
   SHOW VARIABLES LIKE 'character_set%';
   ```
2. **Tomcat 側**

   ```bash
   sudo grep -i exception /var/log/tomcat10/catalina.out
   sudo grep -i error /var/log/tomcat10/catalina.out
   ```
3. **JVM メトリクス確認**

   * JMX や `jstat` で GC ログ、スレッド数、ヒープ使用量を一通りチェック

---

# 7. 付録：MySQL ネイティブインストール（ソースビルド）

APT パッケージではなく MySQL 8.0.33 をソースからビルド＆インストールする手順。  
ATRS を稼働させる MySQL 環境をパッケージに依存せずに再現したい場合に利用。

---

## 7.1 ビルドに必要なパッケージインストール

```bash
sudo apt update
sudo apt install -y \
  build-essential \
  cmake \
  libncurses5-dev \
  libssl-dev \
  bison \
  zlib1g-dev \
  libaio-dev
````

* **build-essential**: GCC/G++ や make など基本ツール
* **cmake**: MySQL のビルド構成を生成
* **libncurses5-dev**: MySQL CLI ツール依存
* **libssl-dev, zlib1g-dev**: SSL／圧縮対応
* **bison**: SQL パーサ生成用
* **libaio-dev**: 非同期 I/O サポート

> **ポイント**: 依存パッケージが欠けると CMake 構成でエラーになるため、必ず先に全てインストールする。

---

## 7.2 ソースコード取得と展開

```bash
cd /usr/local/src
sudo wget https://dev.mysql.com/get/Downloads/MySQL-8.0/mysql-8.0.33.tar.gz
sudo tar zxvf mysql-8.0.33.tar.gz
cd mysql-8.0.33
```

* **/usr/local/src** にソースを格納
* バージョン番号は必要に応じて変更

> **ポイント**: 権限のあるディレクトリで作業しないと later steps のインストールで権限エラーになる。

---

## 7.3 コンパイルとインストール

```bash
mkdir build && cd build
cmake .. \
  -DCMAKE_INSTALL_PREFIX=/usr/local/mysql \
  -DWITH_SSL=system \
  -DWITH_ZLIB=system \
  -DWITH_NUMA=0
make -j$(nproc)
sudo make install
```

* **CMAKE\_INSTALL\_PREFIX**: インストール先パス
* **WITH\_SSL/ZLIB**: システムライブラリを利用
* **WITH\_NUMA=0**: NUMA 対応を無効化（不要なエラー回避）

> **ポイント**: `-j$(nproc)` で並列ビルド、環境によっては `-j4` など適宜調整。

---

## 7.4 ディレクトリ・ユーザー設定

```bash
sudo groupadd mysql      || true
sudo useradd -r -g mysql -s /bin/false mysql || true
sudo mkdir -p /usr/local/mysql/data /var/run/mysqld
sudo chown -R mysql:mysql /usr/local/mysql /var/run/mysqld
```

* **mysql ユーザー**: システムユーザーとしてログイン権限なし
* **データディレクトリ**: `/usr/local/mysql/data`
* **ソケットディレクトリ**: `/var/run/mysqld`

> **ポイント**: 所有者／グループ設定を誤ると mysqld 起動時にデータディレクトリへアクセスできず致命エラー。

---

## 7.5 初期化・サービス登録・起動

```bash
# 7.5.1 データディレクトリ初期化（パスワードなし root）
sudo /usr/local/mysql/bin/mysqld \
  --initialize-insecure \
  --basedir=/usr/local/mysql \
  --datadir=/usr/local/mysql/data \
  --user=mysql

# 7.5.2 SysV スクリプト登録
sudo cp /usr/local/mysql/support-files/mysql.server /etc/init.d/mysql

# 7.5.3 systemd 再読み込み＆自動起動設定
sudo systemctl daemon-reload
sudo systemctl enable mysql
sudo systemctl start mysql

# 7.5.4 root パスワード設定（任意）
mysql -u root -e "ALTER USER 'root'@'localhost' IDENTIFIED BY 'root'; FLUSH PRIVILEGES;"
```

* **--initialize-insecure**: 最初の root パスワードを設定せずに起動
* **mysql.server**: SysV 互換スクリプトを systemd で管理
* **ALTER USER**: 初期 root パスワード設定

> **ポイント**: `initialize-insecure` はセキュリティリスクにつながるため、必ず本番前に secure\_installation や強力なパスワード設定を実施。

---

以上でソースビルドによる MySQL ネイティブインストールは完了。


## 8. オマケ：MariaDB への変更点

MySQL 用手順から以下のみ差し替えてください。その他の設定や SQL 変換は MySQL と同様に動作します。

---

### 8.1 Spring プロパティ

```diff
--- a/atrs-infra.properties
+++ b/atrs-infra.properties
@@
-database.url=jdbc:mysql://localhost:3306/atrs?useSSL=false&serverTimezone=UTC&characterEncoding=UTF-8
+database.url=jdbc:mariadb://localhost:3306/atrs?useSSL=false&serverTimezone=UTC&characterEncoding=UTF-8

-database.driverClassName=com.mysql.cj.jdbc.Driver
+database.driverClassName=org.mariadb.jdbc.Driver
````

---

### 8.2 Tomcat JNDI リソース

```diff
--- a/$CATALINA_HOME/conf/Catalina/localhost/atrs.xml
+++ b/$CATALINA_HOME/conf/Catalina/localhost/atrs.xml
@@
-      driverClassName="com.mysql.cj.jdbc.Driver"
-      url="jdbc:mysql://dbhost:3306/atrs?useSSL=false&amp;serverTimezone=UTC&amp;characterEncoding=UTF-8"
+      driverClassName="org.mariadb.jdbc.Driver"
+      url="jdbc:mariadb://dbhost:3306/atrs?useSSL=false&amp;serverTimezone=UTC&amp;characterEncoding=UTF-8"
```

---

### 8.3 Maven POM プロファイル

```diff
--- a/atrs-initdb/pom.xml
+++ b/atrs-initdb/pom.xml
@@
-  <id>integration-test-mysql</id>
+  <id>integration-test-mariadb</id>  <!-- 任意で名称変更 -->

@@
-     <db.groupId>com.mysql</db.groupId>
-     <db.artifactId>mysql-connector-j</db.artifactId>
-     <db.version>8.0.33</db.version>
+     <db.groupId>org.mariadb.jdbc</db.groupId>
+     <db.artifactId>mariadb-java-client</db.artifactId>
+     <db.version>最新バージョン</db.version>
```

---

### 8.4 SQL スクリプト

MySQL と同じ `AUTO_INCREMENT`・`DROP … CASCADE` 削除・日付関数置換で動作します。特別な SQL 変更は不要です。


