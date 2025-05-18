
# ATRS インストール手順書（Ubuntu 22.04 LTS – PostgreSQL版）

## 1. TL;DR

以下のチェックリストに従って進める。完了したらチェックを入れること。

- [ ] **前提環境構築**（OS 更新・Java/Maven/Git/Tomcat インストール）  
- [ ] **PostgreSQL インストール＆データベース準備**  
- [ ] **アプリケーション設定変更**（Spring／Tomcat／Maven）  
- [ ] **SQL スクリプト適用**（DDL/DML 実行＆エラー対処）  
- [ ] **アプリケーションビルド＆デプロイ**  
- [ ] **動作確認とテスト**  

---

## 2. 前提環境構築

Ubuntu 22.04 上で ATRS を稼働させるために必要な OS・ランタイムを整備する。  

### 2.1 OS 更新と共通ツール

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y build-essential curl
````

* **`build-essential`**：GCC／make 等のビルドツール
* **`curl`**：ダウンロードやスクリプト取得に利用

---

### 2.2 Java／Maven／Git インストール

ATRS は Java 17＋Maven ビルドで構成されている。ソース取得には Git を使用。

```bash
sudo apt install -y openjdk-17-jdk maven git
```

* **確認**

  ```bash
  java -version     # OpenJDK 17 が表示されること
  mvn -version      # Maven 3.x が表示されること
  git --version     # Git が正常にインストールされていること
  ```

---

### 2.3 Tomcat10 インストール

ATRS アプリをデプロイするサーブレットコンテナとして Tomcat10 を使用。

#### Option A: apt パッケージで簡易インストール

```bash
sudo apt install -y tomcat10
sudo systemctl enable --now tomcat10
```

* **確認**

  ```bash
  systemctl status tomcat10   # active (running) を確認
  curl -I http://localhost:8080/  # HTTP 200 が返ること
  ```

#### Option B: ソース（バイナリ配布）からネイティブインストール

詳細は付録「Tomcat ネイティブインストール」を参照。

---

**この章のゴール**

* Ubuntu が最新状態
* Java 17／Maven／Git が利用可能
* Tomcat10 が動作中（[http://localhost:8080](http://localhost:8080) にアクセスできる）

---

## 3. PostgreSQL インストール＆データベース準備

ATRS が利用する PostgreSQL をソースパッケージではなく apt でインストールし、UTF-8 環境のデータベースと接続ユーザーを作成する。

---

### 3.1 PostgreSQL インストール

```bash
sudo apt update
sudo apt install -y postgresql postgresql-client
````

* **postgresql**：サーバ本体
* **postgresql-client**：psql CLI などクライアントツール

---

### 3.2 サービス起動確認

```bash
sudo systemctl enable --now postgresql
sudo systemctl status postgresql
```

* **enable**：OS 起動時に自動スタート
* **status**：active (running) を確認

---

### 3.3 データベース作成

PostgreSQL のデフォルトテンプレート（template1）が SQL\_ASCII の場合があるため、UTF-8 作成には template0 を指定する。

```bash
sudo -u postgres psql << 'EOF'
-- ATRS 用データベースを UTF-8 で作成
CREATE DATABASE atrs
  WITH
    ENCODING   = 'UTF8'
  , LC_COLLATE = 'en_US.UTF-8'
  , LC_CTYPE   = 'en_US.UTF-8'
  , TEMPLATE   = template0;
EOF
```

* **ENCODING**：文字エンコーディングを UTF-8 に固定
* **LC\_COLLATE/LC\_CTYPE**：ソート＆比較順序を指定
* **TEMPLATE=template0**：既存テンプレートのエンコーディングに依存せず作成

---

### 3.4 接続ユーザー作成と権限付与

```bash
sudo -u postgres psql << 'EOF'
-- ATRS 接続用ユーザー作成
CREATE USER IF NOT EXISTS atrs_user
  WITH PASSWORD 'your_password';

-- 全データベース操作権限付与
GRANT ALL PRIVILEGES ON DATABASE atrs TO atrs_user;
EOF
```

* **CREATE USER IF NOT EXISTS**：再実行安全
* **GRANT ALL PRIVILEGES**：DDL／DML／接続すべてを許可

---

### 3.5 接続確認

```bash
psql -U atrs_user -d atrs -h localhost -W -c "\dt"
```

* `\dt` でテーブル一覧（現状は空）が表示されれば OK

---

**この章のゴール**

* PostgreSQL サーバがインストールされ、起動している
* ATRS 用データベース `atrs` が UTF-8 で作成されている
* 接続ユーザー `atrs_user` に権限が付与されている


---

## 4. アプリケーション設定変更

````markdown
## 4. アプリケーション設定変更（差分のみ）

ATRS の標準リポジトリではすでに PostgreSQL 用に設定されているため、この章で行う「追加修正はありません」。念のため「元ファイルと同じであること」を diff 形式で明示します。

---

### 4.1 Spring プロパティ

**対象**  
`atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties`

```diff
--- atrs-infra.properties (original)
+++ atrs-infra.properties (current)
@@ -1,5 +1,5 @@
-database=POSTGRESQL
-database.url=jdbc:postgresql://localhost:5432/atrs
-database.username=postgres
-database.password=postgres
-database.driverClassName=org.postgresql.Driver
+# すべて PostgreSQL 用にデフォルト設定済み
+# （変更不要）
````

---

### 4.2 Maven SQL プラグインプロファイル

**対象**
`atrs-initdb/pom.xml` の `<profiles>` セクション

```diff
--- pom.xml (original)
+++ pom.xml (current)
@@ -10,12 +10,12 @@
-  <profile>
-    <id>integration-test-postgres</id>
-    <activation>
-      <activeByDefault>true</activeByDefault>
-    </activation>
-    <properties>
-      <!-- PostgreSQL 用設定 -->
-      <db.url>jdbc:postgresql://127.0.0.1:5432/atrs</db.url>
-      <db.username>postgres</db.username>
-      <db.password>postgres</db.password>
-      <!-- 以下省略 -->
-    </properties>
-  </profile>
+  <!-- integration-test-postgres プロファイルは
+       デフォルトで PostgreSQL 用設定済みのため
+       追加修正不要 -->
```






---

## 5. パッケージインストール

```bash
sudo apt update
sudo apt install -y \
  openjdk-17-jdk \
  maven \
  git \
  tomcat10

sudo systemctl enable --now tomcat10
````

---

## 6. PostgreSQL 17.5 のビルド・インストール・設定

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

sudo ./configure --prefix=/usr/local/pgsql/17.5 --with-openssl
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

### 6.4 PATH の設定

```bash
echo 'export PATH=/usr/local/pgsql/17.5/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### 6.5 認証設定（pg\_hba.conf）の調整

```bash
sudo sed -i "s/^#\(host\s\+all\s\+all\s\+127\.0\.0\.1\/32\s\+\)peer/\1md5/" /usr/local/pgsql/17.5/data/pg_hba.conf
# または手動で下記を追加
# host    all     all     127.0.0.1/32    md5
```

---

## 7. ソースコード取得

1. **作業ディレクトリ準備**  

   ```bash
   cd 
   mkdir -p workspace/atrs
   cd workspace/atrs
   ```

2. **リポジトリクローン**

   ```bash
   git clone --branch 1.11.0.RELEASE https://github.com/Macchinetta/atrs.git
   cd atrs
   ```

3. **モジュール構成確認**

   ```bash
   ls -1
   # atrs-domain/
   # atrs-env/
   # atrs-initdb/
   # atrs-web/
   # pom.xml
   ```

4. **Git 状態チェック**

   ```bash
   git status    # “On branch 1.11.0.RELEASE” を確認
   git rev-parse HEAD  # コミットハッシュを控える
   ```

---

## 8. データベース接続設定

1. **PostgreSQL へ接続**

   ```bash
   psql -U postgres -d postgres
   ```

2. **ATRS 用 DB／ユーザー作成**

   ```sql
   -- PostgreSQL は IF NOT EXISTS 非対応のため、直接作成
   CREATE DATABASE atrs WITH ENCODING='UTF8';
   CREATE USER atrs_user WITH PASSWORD 'atrs_pass';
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
   mvn clean sql:execute -P integration-test-postgres 2>&1 | tee migrate.log
   ```

2. **実行ログ確認**

   ```bash
   grep "BUILD SUCCESS" migrate.log
   ```

3. **テーブル一覧／データ件数チェック**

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

### 10.2 成果物確認

```bash
ls atrs-web/target
# → atrs-web-1.11.0.RELEASE.war が出力されること
```

* WAR ファイルが生成されていれば成功
* 見当たらない場合は Maven ログの `ERROR` を確認

---

## 11. Tomcat へのデプロイ

### 11.1 既存アプリ停止＆削除

```bash
sudo systemctl stop tomcat10
sudo rm -rf /var/lib/tomcat10/webapps/atrs*
```

* 古い WAR と展開済みディレクトリを完全にクリア

### 11.2 WAR 配置

```bash
sudo cp ~/workspace/atrs/atrs-web/target/atrs-web-1.11.0.RELEASE.war \
         /var/lib/tomcat10/webapps/atrs.war
```

* 配置後、Tomcat が自動で WAR を展開

### 11.3 Tomcat 起動＆状態確認

```bash
sudo systemctl start tomcat10
sudo systemctl status tomcat10
```

* `active (running)` が表示されれば起動成功

### 11.4 デプロイログ確認

```bash
# リアルタイムログ監視
sudo journalctl -u tomcat10 -f --since "1 minute ago"

# Catalina.out の最新ログを確認
sudo tail -n 50 /var/log/tomcat10/catalina.out
```

* `ServletRegistrationBean` の INFO が出力されていること
* `ERROR` や `SEVERE` 行がないか要チェック

---

## 12. 起動確認

### 12.1 ブラウザからアクセス

```
http://<サーバーIP>:8080/atrs/
```

* トップページが正常に表示されること

#### 12.2 基本機能テスト

| No. | 操作            | 期待結果           |
| --- | ------------- | -------------- |
| 1   | 会員登録          | 登録完了メッセージが表示   |
| 2   | ログイン          | ユーザー名が画面上部に表示  |
| 3   | 空席照会          | 検索結果がリスト表示     |
| 4   | フライト選択 → 予約確定 | 「予約が完了しました」と表示 |
| 5   | マイページ         | 予約一覧が正しく表示     |

### 12.3 データベースチェック

```bash
# 最新会員を確認
sudo -u postgres psql -d atrs -c \
  "SELECT customer_no, kanji_family_name FROM MEMBER ORDER BY customer_no DESC LIMIT 1;"

# 予約テーブル確認
sudo -u postgres psql -d atrs -c \
  "SELECT * FROM RESERVATION WHERE customer_no = '<顧客No>';"
```

* MEMBER テーブルにレコードが存在
* RESERVATION / RESERVE\_FLIGHT にデータが入っている

### 12.4 ログ最終確認

```bash
# Tomcat に例外がないか
sudo grep -i exception /var/log/tomcat10/catalina.out

# PostgreSQL にエラーがないか
sudo grep -i error /var/log/postgresql/postgresql-17.5-main.log
```

* 両ログとも致命的なエラー／例外が出ていなければ完了


# Option B: ソース（バイナリ配布）からネイティブインストール

Ubuntu 標準のパッケージ版ではなく、公式バイナリを直接取得して Tomcat10.1.x を `/opt/tomcat` にインストールし、systemd でサービス化する手順。

```bash
# 1. tomcat 用ユーザー・グループ作成
sudo groupadd tomcat     || true
sudo useradd -r -g tomcat -s /bin/false tomcat

# 2. インストール先ディレクトリ作成
sudo mkdir -p /opt/tomcat
sudo chown tomcat:tomcat /opt/tomcat

# 3. 公式バイナリダウンロード（バージョンは最新を確認して置き換え）
cd /tmp
wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.16/bin/apache-tomcat-10.1.16.tar.gz

# 4. 展開＆配置
sudo tar zxvf apache-tomcat-10.1.16.tar.gz -C /opt/tomcat --strip-components=1
sudo chown -R tomcat:tomcat /opt/tomcat

# 5. systemd ユニットファイル作成
cat << 'EOF' | sudo tee /etc/systemd/system/tomcat.service
[Unit]
Description=Apache Tomcat Web Application Server
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat

Environment="JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64"
Environment="CATALINA_PID=/opt/tomcat/temp/tomcat.pid"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_BASE=/opt/tomcat"
Environment="CATALINA_OPTS=-Xms512M -Xmx1024M"
Environment="JAVA_OPTS=-Djava.security.egd=file:///dev/urandom"

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

[Install]
WantedBy=multi-user.target
EOF

# 6. systemd 登録＆起動
sudo systemctl daemon-reload
sudo systemctl enable --now tomcat

# 7. 動作確認
sudo systemctl status tomcat
curl -I http://localhost:8080
````

**ポイント**

  * `JAVA_HOME` は環境に応じて調整
  * `/opt/tomcat` 以下は常に `tomcat:tomcat` 所有に
  * JVMオプションやメモリ設定は `CATALINA_OPTS`／`JAVA_OPTS` で変更可能

