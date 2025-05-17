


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
  tomcat10 


# PostgreSQL／Tomcat サービス起動
sudo systemctl enable --now tomcat10
````

---


### 5.1 PostgreSQL のビルド・インストール・起動・設定（v17.5）

ATRS が利用する PostgreSQL **17.5** をソースからビルドし、サービス化して自動起動・基本設定を行う。

#### 5.1.1 ビルドに必要なパッケージをインストール

```bash
sudo apt update
sudo apt install -y \
  build-essential \
  libreadline-dev \
  zlib1g-dev \
  flex \
  bison \
  libxml2-dev \
  libxslt1-dev \
  libssl-dev
````

#### 5.1.2 ソースコード取得とビルド

```bash
cd /usr/local/src
sudo git clone --branch REL_17_STABLE https://github.com/postgres/postgres.git postgresql-17.5
cd postgresql-17.5
sudo ./configure \
  --prefix=/usr/local/pgsql/17.5 \
  --with-openssl \
  --with-includes=/usr/local/include \
  --with-libraries=/usr/local/lib
sudo make -j"$(nproc)"
sudo make install
```

#### 5.1.3 データディレクトリ初期化とユーザー準備

```bash
sudo useradd -m postgres
sudo mkdir -p /usr/local/pgsql/17.5/data
sudo chown postgres:postgres /usr/local/pgsql/17.5/data

sudo -u postgres /usr/local/pgsql/17.5/bin/initdb \
  --encoding=UTF8 \
  --locale=en_US.UTF-8 \
  -D /usr/local/pgsql/17.5/data
```

#### 5.1.4 systemd サービス登録と起動

```bash
cat << 'EOF' | sudo tee /etc/systemd/system/postgresql-17.5.service
[Unit]
Description=PostgreSQL 17.5 Database Server
After=network.target

[Service]
Type=forking
User=postgres
ExecStart=/usr/local/pgsql/17.5/bin/pg_ctl start   -D /usr/local/pgsql/17.5/data -l /usr/local/pgsql/17.5/data/logfile
ExecStop=/usr/local/pgsql/17.5/bin/pg_ctl stop    -D /usr/local/pgsql/17.5/data
ExecReload=/usr/local/pgsql/17.5/bin/pg_ctl reload -D /usr/local/pgsql/17.5/data

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now postgresql-17.5
sudo systemctl status postgresql-17.5
```

#### 5.1.5 接続確認と初期設定

```bash
# 接続＆バージョン確認
sudo -u postgres /usr/local/pgsql/17.5/bin/psql -c "SELECT version();"

# アプリ用 DB／ユーザー作成
sudo -u postgres /usr/local/pgsql/17.5/bin/psql << 'EOSQL'
CREATE DATABASE atrs WITH ENCODING='UTF8';
CREATE USER atrs_user WITH PASSWORD 'atrs_pass';
GRANT ALL PRIVILEGES ON DATABASE atrs TO atrs_user;
EOSQL
```

## 6. ソースコード取得

ATRS のソースを GitHub から取得し、動作に必要なモジュール構成を確認する。

---

### 6.1 作業ディレクトリ準備

```bash
# ホームディレクトリ直下に作業用ディレクトリを作成
cd ~
mkdir -p workspace/atrs
cd workspace/atrs
````

### 6.2 リポジトリクローン

```bash
# ATRS の 1.11.0.RELEASE ブランチをチェックアウト
git clone --branch 1.11.0.RELEASE https://github.com/Macchinetta/atrs.git
cd atrs
```

### 6.3 モジュール構成確認

```bash
# プロジェクトルートでディレクトリ一覧を確認
ls -1
```

出力例：

```
atrs-domain/
atrs-env/
atrs-initdb/
atrs-web/
pom.xml
```

* **atrs-domain**：ドメインロジック
* **atrs-env**   ：環境設定（DataSource, JNDI 等）
* **atrs-initdb**：DDL/DML スクリプト＋Maven プロファイル
* **atrs-web**   ：Web アプリケーション（Spring MVC）
* **pom.xml**    ：親 POM（全モジュール統括）

---

### 6.4 Git 状態チェック

```bash
# 正しいブランチ／コミットか確認
git status
git rev-parse HEAD
```

* `git status` で「On branch 1.11.0.RELEASE」が出ること
* `git rev-parse HEAD` のコミットハッシュを控えておく


## 7. データベース設定

ATRS 用に PostgreSQL をセットアップし、アプリケーションが利用する DB／ユーザーを作成、Spring の接続設定を反映する。

---

### 7.1 PostgreSQL 初期ユーザー／DB 作成

```bash
sudo -u postgres psql << 'EOSQL'
-- ATRS 用データベースを UTF8 で作成（存在しない場合のみ）
CREATE DATABASE IF NOT EXISTS atrs WITH ENCODING='UTF8';

-- 接続用ユーザー作成／権限付与
CREATE USER IF NOT EXISTS atrs_user WITH PASSWORD 'atrs_pass';
GRANT ALL PRIVILEGES ON DATABASE atrs TO atrs_user;
EOSQL
````

---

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


## 8. スキーマ作成とテストデータ投入

ATRS のテーブル定義（DDL）およびテストデータ（DML）をまとめて投入する。Maven の `sql-maven-plugin` を使用し、PostgreSQL 用プロファイルで実行する。

---

### 8.1 スクリプト実行

```bash
cd atrs-initdb

# 既存テーブルを削除し、新規に作成 → テストデータ投入まで一括実行
mvn clean sql:execute -P integration-test-postgres
````

* **clean**：前回の成果物を削除
* **sql\:execute**：

  1. `00000_drop_all_tables.sql` → 既存テーブル削除
  2. `00100_create_all_tables.sql` → テーブル定義
  3. `002xx_*.sql` → テストデータ投入

---

### 8.2 実行結果確認

```bash
# 成功メッセージ確認
grep "BUILD SUCCESS" target/migrate.log

# 主なテーブル一覧を確認
sudo -u postgres psql -d atrs -c "\dt"

# テストデータ件数を確認
sudo -u postgres psql -d atrs -c "SELECT COUNT(*) FROM MEMBER;"
sudo -u postgres psql -d atrs -c "SELECT COUNT(*) FROM FLIGHT;"
```

* `\dt`：データベース内のテーブル一覧
* `SELECT COUNT(*)`：テストデータが想定件数投入されているかチェック

---

## 9. アプリケーションビルド

ATRS の各モジュールをコンパイルし、最終的な WAR を生成する手順。

---

### 9.1 ビルドコマンド実行

```bash
# プロジェクトルートに移動
cd ~/workspace/atrs/atrs

# テストをスキップして高速ビルド
mvn clean package -DskipTests
````

* **clean**：前回ビルド結果を消去
* **package**：`pom.xml` 定義に基づき各モジュールをコンパイル・パッケージ
* **-DskipTests**：テスト実行をスキップし、ビルド時間を短縮

---

### 9.2 ビルド成果物の確認

```bash
# Web モジュールのターゲットディレクトリを確認
ls atrs-web/target
```

期待される出力例：

```
atrs-web-1.11.0.RELEASE.war
```

* `atrs-web/target/atrs-web-1.11.0.RELEASE.war` が生成されていれば成功
* 生成されない場合は、Maven ログ中の ERROR を確認し、依存設定やソースの整合性を見直す

---

## 10. Tomcat へのデプロイ

ATRS WAR を Tomcat10 に配置し、アプリを起動する手順。

---

### 10.1 既存アプリの停止・削除

```bash
# Tomcat サービス停止
sudo systemctl stop tomcat10

# 既存の ATRS アプリ・ワーニング削除
sudo rm -rf /var/lib/tomcat10/webapps/atrs*
````

* `/var/lib/tomcat10/webapps/` にある `atrs` 関連の古い WAR／展開ディレクトリを全て削除。

---

### 10.2 WAR の配置

```bash
# ビルド済み WAR をコピーして atrs.war にリネーム
sudo cp ~/workspace/atrs/atrs-web/target/atrs-web-1.11.0.RELEASE.war \
         /var/lib/tomcat10/webapps/atrs.war
```

* Tomcat は起動時に `atrs.war` を自動展開し、`atrs/` コンテキストを生成。

---

### 10.3 Tomcat の起動

```bash
# Tomcat サービス起動
sudo systemctl start tomcat10

# 起動状態を確認
sudo systemctl status tomcat10
```

* `active (running)` が表示されれば起動成功。

---

### 10.4 デプロイログ確認

```bash
# journalctl でリアルタイムログ
sudo journalctl -u tomcat10 -f --since "1 minute ago"

# Tomcat 標準ログファイル確認
sudo tail -n 50 /var/log/tomcat10/catalina.out
```

* **注意**

  * ログに `INFO  o.s.b.w.servlet.ServletRegistrationBean : Mapping servlet ...` と出ればデプロイ完了
  * `ERROR` や `SEVERE` が出ていないか重点チェック

---

## 11. 起動確認

Tomcat にデプロイした ATRS が正しく起動・動作しているかを確認する。

---

### 11.1 ブラウザからアクセス

1. Web ブラウザで以下 URL にアクセス  
```

http\://<サーバーIP>:8080/atrs/

````
2. トップページが表示されることを確認  
- メニューやロゴが崩れていないか  
- 「ログイン」「会員登録」リンクが表示されるか  

---

### 11.2 基本機能の動作確認

以下の一連操作を行い、エラーが発生しないことを確認する。

| No. | 操作                      | 期待結果                                             |
|-----|---------------------------|------------------------------------------------------|
| 1   | 会員登録画面へ遷移        | フォームが表示される                                 |
| 2   | 新規会員を登録（適当な値） | 登録完了メッセージが表示される                       |
| 3   | ログイン                  | ユーザー名が画面上部に表示される                     |
| 4   | 空席照会                  | 出発地・到着地を選んで検索 → 運賃表がリスト表示される |
| 5   | フライト選択 → 予約確定   | 予約確認画面に遷移し「予約が完了しました」と表示      |
| 6   | マイページへ遷移          | 自分の予約一覧が表示される                           |

---

### 11.3 データベース状態のチェック

```bash
# 登録した顧客情報を確認
sudo -u postgres psql -d atrs -c "SELECT customer_no, kanji_family_name FROM MEMBER ORDER BY customer_no DESC LIMIT 1;"

# 予約情報を確認
sudo -u postgres psql -d atrs -c "SELECT * FROM RESERVATION WHERE customer_no = '<登録した顧客No.'>;"
````

* `MEMBER` テーブルに登録したレコードが存在
* `RESERVATION`, `RESERVE_FLIGHT` に予約データが入っている

---

### 11.4 ログの最終確認

```bash
# Tomcat ログに例外が出ていないか
sudo grep -i exception /var/log/tomcat10/catalina.out

# PostgreSQL ログにエラーが出ていないか
sudo grep -i error /var/log/postgresql/postgresql-17.5-main.log
```

* いずれにも赤字エラー・例外スタックトレースが含まれないこと

---

以上で ATRS の起動・基本動作確認は完了です。
問題がなければ運用環境への展開準備を進めてください。




