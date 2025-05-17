
# ATRS インストール手順書（Ubuntu 22.04 LTS）


---

## 1. 目的

- Ubuntu 上で ATRS（Airline Ticket Reservation System）を動作させる  
- Web ブラウザから操作できる状態まで導入する  

---

## 2. 対象読者

- Linux（Ubuntu）でサーバ運用・アプリ開発経験がある方  
- Java／Spring／Maven／Tomcat の基本操作を理解している方  
- SQL（PostgreSQL）や CLI ツール利用に慣れている方  

---

## 3. 動作確認環境

| コンポーネント      | バージョン    | 入手方法・備考                |
|----------------------|---------------|-------------------------------|
| OS                   | Ubuntu 22.04 LTS  | —                             |
| Java VM              | OpenJDK 17      | `apt install openjdk-17-jdk`  |
| Maven                | 3.8.6         | `apt install maven`           |
| Git                  | 任意           | `apt install git`             |
| Tomcat               | 10.1.x        | `apt install tomcat10`        |
| PostgreSQL           | 17.5 (ソースビルド) | 以下でソースからインストール  |

---

## 4. 前提条件

- Ubuntu 22.04 を管理者権限で操作できる  
- ネットワーク経由で Maven 中央リポジトリ・GitHub にアクセス可能  
- `sudo` によるパッケージ管理とサービス起動が行える  

---

## 5. パッケージインストール

1. パッケージリスト更新・基本ツール導入  

```bash
   sudo apt update
   sudo apt install -y \
     openjdk-17-jdk \
     maven \
     git \
     tomcat10
```

2. Tomcat サービスを有効化・起動

```bash
sudo systemctl enable --now tomcat10
```

---

## 6. PostgreSQL 17.5 のビルド／インストール

ATRS 用に PostgreSQL 17.5 をソースからビルドし、systemd サービスを構成する。

### 6.1 ビルド依存パッケージ

```bash
sudo apt install -y \
  build-essential \
  libreadline-dev \
  zlib1g-dev \
  flex \
  bison \
  libxml2-dev \
  libxslt1-dev \
  libssl-dev
```

### 6.2 ソース取得・ビルド・インストール

```bash
cd /usr/local/src
sudo git clone --branch REL_17_STABLE \
  https://github.com/postgres/postgres.git postgresql-17.5
cd postgresql-17.5

sudo ./configure \
  --prefix=/usr/local/pgsql/17.5 \
  --with-openssl
sudo make -j"$(nproc)"
sudo make install
```

### 6.3 データディレクトリ初期化

```bash
sudo useradd -m postgres
sudo mkdir -p /usr/local/pgsql/17.5/data
sudo chown postgres:postgres /usr/local/pgsql/17.5/data

sudo -u postgres /usr/local/pgsql/17.5/bin/initdb \
  --encoding=UTF8 \
  --locale=en_US.UTF-8 \
  -D /usr/local/pgsql/17.5/data
```

### 6.4 systemd サービス化・起動

```bash
cat << 'EOF' | sudo tee /etc/systemd/system/postgresql-17.5.service
[Unit]
Description=PostgreSQL 17.5
After=network.target

[Service]
Type=forking
User=postgres
ExecStart=/usr/local/pgsql/17.5/bin/pg_ctl start -D /usr/local/pgsql/17.5/data -l /usr/local/pgsql/17.5/data/logfile
ExecStop=/usr/local/pgsql/17.5/bin/pg_ctl stop  -D /usr/local/pgsql/17.5/data
ExecReload=/usr/local/pgsql/17.5/bin/pg_ctl reload -D /usr/local/pgsql/17.5/data

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now postgresql-17.5
sudo systemctl status postgresql-17.5
```

---

## 7. ソースコード取得

1. **作業ディレクトリ準備**  

```bash
   cd ~
   mkdir -p workspace/atrs
   cd workspace/atrs
````

2. **リポジトリクローン**

```bash
git clone --branch 1.11.0.RELEASE https://github.com/Macchinetta/atrs.git
cd atrs
```

3. **モジュール構成確認**

   ```bash
   ls -1
   ```

   ```
   atrs-domain/
   atrs-env/
   atrs-initdb/
   atrs-web/
   pom.xml
   ```

4. **Git 状態チェック**

   ```bash
   git status
   git rev-parse HEAD
   ```

   * `On branch 1.11.0.RELEASE` が表示されること
   * `git rev-parse HEAD` のハッシュをメモ

---

## 8. データベース接続設定

1. **PostgreSQL へ接続**

   ```bash
   sudo -u postgres psql
   ```

2. **ATRS 用 DB／ユーザー作成**

   ```sql
   CREATE DATABASE IF NOT EXISTS atrs WITH ENCODING='UTF8';
   CREATE USER IF NOT EXISTS atrs_user WITH PASSWORD 'atrs_pass';
   GRANT ALL PRIVILEGES ON DATABASE atrs TO atrs_user;
   \q
   ```

3. **Spring 設定反映**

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

## 9. スキーマ作成とテストデータ投入

1. **SQL スクリプト実行**

   ```bash
   cd atrs-initdb
   mvn clean sql:execute -P integration-test-postgres
   ```

2. **実行ログ確認**

   ```bash
   grep "BUILD SUCCESS" target/migrate.log
   ```

3. **テーブル一覧／件数チェック**

   ```bash
   sudo -u postgres psql -d atrs -c "\dt"
   sudo -u postgres psql -d atrs -c "SELECT COUNT(*) FROM MEMBER;"
   sudo -u postgres psql -d atrs -c "SELECT COUNT(*) FROM FLIGHT;"
   ```

---

## 10. アプリケーションビルド

### 10.1 ビルドコマンド

```bash
# プロジェクトルートへ移動
cd ~/workspace/atrs/atrs

# テストスキップかつクリーンビルド
mvn clean package -DskipTests
````

* `clean`：前回ビルド成果物を削除
* `package`：各モジュールをコンパイル・パッケージ
* `-DskipTests`：テストを飛ばしてビルド時間を短縮

---

### 10.2 成果物確認

```bash
ls atrs-web/target
# → atrs-web-1.11.0.RELEASE.war が出力されること
```

* WAR ファイルが生成されていれば成功
* 見当たらない場合は Maven ログの `ERROR` を確認

## 11. Tomcat へのデプロイ

### 11.1 既存アプリ停止＆削除

```bash
sudo systemctl stop tomcat10
sudo rm -rf /var/lib/tomcat10/webapps/atrs*
````

* 古い WAR と展開済みディレクトリを完全にクリアする

---

### 11.2 WAR 配置

```bash
sudo cp ~/workspace/atrs/atrs-web/target/atrs-web-1.11.0.RELEASE.war \
         /var/lib/tomcat10/webapps/atrs.war
```

* 配置後、Tomcat が自動で WAR を展開してアプリを配置する

---

### 11.3 Tomcat 起動＆状態確認

```bash
sudo systemctl start tomcat10
sudo systemctl status tomcat10
```

* `active (running)` が表示されれば起動成功

---

### 11.4 デプロイログ確認

```bash
# リアルタイムで Tomcat のログを監視
sudo journalctl -u tomcat10 -f --since "1 minute ago"

# Catalina.out の最新ログを確認
sudo tail -n 50 /var/log/tomcat10/catalina.out
```

* `ServletRegistrationBean` の INFO メッセージが出力されていること
* `ERROR` や `SEVERE` 行がないか重点的にチェックする


## 12. 起動確認

### 12.1 ブラウザからアクセス

```

http\://<サーバーIP>:8080/atrs/

````

- トップページが正常に表示されること  

---

### 12.2 基本機能テスト

| No. | 操作                      | 期待結果                                 |
|-----|---------------------------|------------------------------------------|
| 1   | 会員登録                  | 登録完了メッセージが表示                |
| 2   | ログイン                  | ユーザー名が画面上部に表示              |
| 3   | 空席照会                  | 検索結果がリスト表示                    |
| 4   | フライト選択 → 予約確定   | 「予約が完了しました」と表示             |
| 5   | マイページ                | 予約一覧が正しく表示                    |

---

### 12.3 データベースチェック

```bash
# 最新会員を確認
sudo -u postgres psql -d atrs -c \
  "SELECT customer_no, kanji_family_name FROM MEMBER ORDER BY customer_no DESC LIMIT 1;"

# 予約テーブル確認
sudo -u postgres psql -d atrs -c \
  "SELECT * FROM RESERVATION WHERE customer_no = '<顧客No>';"

````

---

### 12.4 ログ最終確認

```bash
# Tomcat に例外がないか
sudo grep -i exception /var/log/tomcat10/catalina.out

# PostgreSQL にエラーがないか
sudo grep -i error /var/log/postgresql/postgresql-17.5-main.log
```

* 両ログとも致命的なエラー／例外が出ていなければ完了



