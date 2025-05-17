


以下では、Ubuntu 22.04 LTS 上に ATRS（Airline Ticket Reservation System）を構築し、Web ブラウザから利用可能な状態まで導入する手順をまとめています。

---

## 1. 目的

本手順書は、Ubuntu 22.04 LTS 上に ATRS を構築し、  
Web ブラウザから利用可能な状態まで導入することを目的とします。

---

## 2. 対象読者

- Linux（Ubuntu）でサーバ運用やアプリケーション開発の経験がある方  
- Java／Spring／Maven／Tomcat の基本操作が理解できる方  
- SQL（PostgreSQL）やコマンドラインツールの利用に慣れている方  

---

## 3. 動作確認環境

| 項目            | バージョン             | 備考                                |
|-----------------|------------------------|-------------------------------------|
| OS              | Ubuntu 22.04 LTS       | 任意の Linux ディストリビューション可 |
| Java VM         | OpenJDK 17             |                                     |
| Tomcat          | 10.1.x                 | apt の `tomcat10` パッケージ利用    |
| PostgreSQL      | 15.4                   | apt の `postgresql-15`              |
| Maven           | 3.8.6                  | apt の `maven` または手動インストール |
| IDE（任意）     | Spring Tool Suite 4    | GUI デプロイ作業を行う場合          |

---

## 4. 前提条件

- Ubuntu 22.04 インストール済み  
- ネットワークから Maven セントラルおよび GitHub にアクセス可能  
- `sudo` でパッケージ管理・サービス制御が可能  

---

## 5. パッケージインストール

```bash
sudo apt update
sudo apt install -y \
  openjdk-17-jdk \
  maven \
  git \
  tomcat10 \
  postgresql-15 \
  postgresql-client-15

# PostgreSQL／Tomcat サービス起動
sudo systemctl enable --now postgresql
sudo systemctl enable --now tomcat10
````

---

## 6. ソースコード取得

```bash
cd ~
git clone --branch 1.11.0.RELEASE https://github.com/Macchinetta/atrs.git
cd atrs
```

---

## 7. データベース設定

### 7.1 PostgreSQL 初期ユーザー／DB 作成

```bash
sudo -u postgres psql << 'EOSQL'
CREATE DATABASE atrs WITH ENCODING='UTF8';
CREATE USER atrs_user WITH PASSWORD 'atrs_pass';
GRANT ALL PRIVILEGES ON DATABASE atrs TO atrs_user;
EOSQL
```

### 7.2 Spring DataSource 設定反映

```diff
--- atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties.orig
+++ atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties
@@
-database.url=jdbc:postgresql://127.0.0.1:5432/atrs
-database.username=postgres
-database.password=postgres
+database.url=jdbc:postgresql://127.0.0.1:5432/atrs
+database.username=atrs_user
+database.password=atrs_pass
```

---

## 8. スキーマ作成とテストデータ投入

```bash
cd atrs-initdb
mvn clean sql:execute -P integration-test-postgres
```

* `00000_drop_all_tables.sql`：既存テーブル削除
* `00100_create_all_tables.sql`：テーブル定義
* `002xx_*.sql`：テストデータ投入

---

## 9. アプリケーションビルド

```bash
cd ~/atrs
mvn clean package -DskipTests
```

* WAR は `atrs-web/target/atrs-web-1.11.0.RELEASE.war` に生成

---

## 10. Tomcat へのデプロイ

```bash
sudo systemctl stop tomcat10
sudo rm -rf /var/lib/tomcat10/webapps/atrs*
sudo cp atrs-web/target/atrs-web-1.11.0.RELEASE.war /var/lib/tomcat10/webapps/atrs.war
sudo systemctl start tomcat10
sudo journalctl -u tomcat10 -f
```

---

## 11. 起動確認

ブラウザで以下にアクセスし、トップ画面が表示されれば成功。

```
http://<サーバーIP>:8080/atrs/
```

* 会員登録、ログイン、空席照会、予約の一連フローが正常に動作することを確認
* エラー時は `/var/log/tomcat10/catalina.out` を参照

