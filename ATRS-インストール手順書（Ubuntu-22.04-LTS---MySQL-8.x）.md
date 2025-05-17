## 1. 目的

- Ubuntu 上に MySQL 8.x を用意し、ATRS（Airline Ticket Reservation System）を稼働させる  
- Web ブラウザから操作できる状態まで導入する  

---

## 2. 対象読者

- Linux（Ubuntu）でサーバ運用・アプリ開発経験がある方  
- Java／Spring／Maven／Tomcat の基本操作を理解している方  
- SQL（MySQL）や CLI ツール利用に慣れている方  

---

## 3. 動作確認環境

| コンポーネント      | バージョン           | 入手方法・備考                |
|---------------------|----------------------|-------------------------------|
| OS                  | Ubuntu 22.04 LTS     | —                             |
| Java VM             | OpenJDK 17           | `apt install openjdk-17-jdk`  |
| Maven               | 3.8.6                | `apt install maven`           |
| Git                 | 任意                 | `apt install git`             |
| Tomcat              | 10.1.x               | `apt install tomcat10`        |
| MySQL               | 8.x                  | `apt install mysql-server`    |

---

## 4. 前提条件

- Ubuntu 22.04 を管理者権限で操作できる  
- ネットワーク経由で Maven 中央リポジトリ・GitHub にアクセス可能  
- `sudo` によるパッケージ管理とサービス起動が行える  

---

## 5. パッケージインストール

```bash
sudo apt update
sudo apt install -y \
  openjdk-17-jdk \
  maven \
  git \
  tomcat10 \
  mysql-server

# Tomcat を起動・有効化
sudo systemctl enable --now tomcat10

# MySQL を起動・有効化
sudo systemctl enable --now mysql
````

---

## 6. MySQL 8.x の初期設定

### 6.1 root パスワード設定

```bash
sudo mysql << 'EOSQL'
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'root';
FLUSH PRIVILEGES;
EOSQL
```

### 6.2 データベース／ユーザー作成

```bash
mysql -uroot -proot << 'EOSQL'
CREATE DATABASE atrs CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE USER 'atrs_user'@'%' IDENTIFIED BY 'atrs_pass';
GRANT ALL PRIVILEGES ON atrs.* TO 'atrs_user'@'%';
FLUSH PRIVILEGES;
EOSQL
```

### 6.3 設定ファイル調整（任意）

#### 文字セット強制

```ini
# /etc/mysql/mysql.conf.d/mysqld.cnf
[mysqld]
character-set-server = utf8mb4
collation-server     = utf8mb4_general_ci
init_connect         = 'SET NAMES utf8mb4'
```

適用後は再起動：

```bash
sudo systemctl restart mysql
```

---

## 7. ソースコード取得

```bash
cd ~
git clone --branch 1.11.0.RELEASE https://github.com/Macchinetta/atrs.git
cd atrs
```

確認：

```bash
ls -1
# atrs-domain/ atrs-env/ atrs-initdb/ atrs-web/ pom.xml
```

---

## 8. アプリケーション設定変更

### 8.1 Spring プロパティ

```diff
--- atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties.orig
+++ atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties
@@
-database=POSTGRESQL
+database=MYSQL

-database.url=jdbc:postgresql://localhost:5432/atrs
+database.url=jdbc:mysql://localhost:3306/atrs?useSSL=false&serverTimezone=UTC&characterEncoding=UTF-8

-database.username=postgres
+database.username=atrs_user

-database.password=postgres
+database.password=atrs_pass

-database.driverClassName=org.postgresql.Driver
+database.driverClassName=com.mysql.cj.jdbc.Driver
```

### 8.2 Tomcat JNDI（不要であればスキップ）

ATRS は直結 JDBC のため通常不要ですが、設定がある場合は以下を MySQL 用に変更してください。

```xml
<Resource name="jdbc/AtrsDS"
          driverClassName="com.mysql.cj.jdbc.Driver"
          url="jdbc:mysql://dbhost:3306/atrs?useSSL=false&amp;serverTimezone=UTC&amp;characterEncoding=UTF-8"
          username="atrs_user"
          password="atrs_pass"
          type="javax.sql.DataSource"/>
```

### 8.3 Maven プロファイル

```diff
--- atrs-initdb/pom.xml.orig
+++ atrs-initdb/pom.xml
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
+     <db.username>atrs_user</db.username>
@@ -56,7 +56,7 @@
-     <db.password>postgres</db.password>
+     <db.password>atrs_pass</db.password>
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

---

## 9. SQL スクリプト実行

```bash
cd atrs-initdb
mvn clean sql:execute -P integration-test-mysql 2>&1 | tee migrate.log

grep "\[INFO\] BUILD SUCCESS" migrate.log
```

* `00000_drop_all_tables.sql`…CASCADE 削除
* `00100_create_all_tables.sql`…AUTO\_INCREMENT 追加
* `002xx_*.sql`…INSERT/PROC 変換

---

## 10. アプリケーションビルド

```bash
cd ~/atrs
mvn clean package -DskipTests
```

生成 WAR：

```bash
ls atrs-web/target/*.war
# atrs-web-1.11.0.RELEASE.war
```

---

## 11. Tomcat デプロイ

```bash
sudo systemctl stop tomcat10
sudo rm -rf /var/lib/tomcat10/webapps/atrs*
sudo cp atrs-web/target/atrs-web-1.11.0.RELEASE.war /var/lib/tomcat10/webapps/atrs.war
sudo systemctl start tomcat10
```

ログ確認：

```bash
sudo journalctl -u tomcat10 -f --since "1 minute ago"
```

---

## 12. 起動確認

ブラウザで `http://<サーバーIP>:8080/atrs/` にアクセスし、

* 会員登録 → ログイン → 空席照会 → 予約フローが正常に動作すること

DB チェック：

```bash
mysql -uatrs_user -patrs_pass -e "SELECT COUNT(*) FROM MEMBER;"
```

---


