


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

---


