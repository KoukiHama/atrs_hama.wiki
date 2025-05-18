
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

PostgreSQL 前提の ATRS では、Spring のデータソース設定だけ実環境に合わせて書き換えれば動作します。Maven の `integration-test-postgres` プロファイルはデフォルトで正しく設定済みのため、変更不要です。

---

### 4.1 Spring プロパティ

**対象ファイル**  
`atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties`

```diff
--- atrs-infra.properties.orig
+++ atrs-infra.properties
@@
-database.url=jdbc:postgresql://127.0.0.1:5432/atrs
-database.username=postgres
-database.password=postgres
+database.url=jdbc:postgresql://127.0.0.1:5432/atrs   # URL は既存のまま
+database.username=atrs_user                         # ← ここだけ実際のユーザー名に
+database.password=atrs_pass                         # ← ここだけ実際のパスワードに
````

* **ここだけ変える**：

  * `database.username`/`database.password` を、先に作成した PostgreSQL ユーザー情報に合わせる

* **このままで OK**：

  * `database=POSTGRESQL`（デフォルト）
  * `database.driverClassName=org.postgresql.Driver`

---

### 4.2 Maven SQL プラグインプロファイル

**対象ファイル**
`atrs-initdb/pom.xml` の `<profiles>` セクション

```diff
--- pom.xml.orig
+++ pom.xml
@@ No changes required in integration-test-postgres profile
```

* **変更不要**：
  `integration-test-postgres` プロファイルは最初から PostgreSQL 用設定になっているので、そのまま使えます。

---

これで `mvn clean sql:execute -P integration-test-postgres` によるスキーマ／テストデータの投入、および Spring アプリ起動時のデータベース接続が問題なく行えます。



---

## 5. SQLスクリプト適用とエラー対処

ATRS のスキーマ定義とテストデータ投入用 SQL を PostgreSQL に一括適用

---

### 5.1 Maven でまとめて適用

```bash
cd atrs-initdb
mvn clean sql:execute -P integration-test-postgres
````

* `clean`：前回の成果物（plugin のキャッシュ）をクリア
* `sql:execute`：`00000_…` → `00100_…` → `00250_…` の順でスクリプトを実行
* `-P integration-test-postgres`：PostgreSQL 用プロファイルを指定

**正常完了条件**

```
[INFO] BUILD SUCCESS
```

---

### 5.2 実行ログとエラー検出

Maven 実行時の出力に `[ERROR]` が含まれていないことを確認する。
ログをファイルに落として grep すると探しやすい。

```bash
mvn clean sql:execute -P integration-test-postgres 2>&1 | tee migrate.log
grep '\[ERROR\]' migrate.log
```

---

## 6. アプリケーションビルド＆デプロイ

スキーマ／テストデータ投入が完了したら、ATRS 本体をビルドし、Tomcat 上にデプロイ、起動確認まで行う。

---

### 6.1 Maven でアプリケーションビルド

```bash
cd [ATRS ルートディレクトリ]
mvn clean package -DskipTests
````

* `clean`：前章で生成された成果物（SQL プラグインのキャッシュなど）を消去
* `package`：アプリケーションをコンパイルし、`atrs-web/target/atrs-web-<version>.war` を生成
* `-DskipTests`：テスト実行をスキップしてビルド時間を短縮

**正常完了条件**

```
[INFO] BUILD SUCCESS
```

---

### 6.2 Tomcat へのデプロイ

#### 6.2.1 レポート出力ディレクトリの作成と権限設定

ATRS 起動時にレポート出力用ディレクトリを自動生成するため、事前にディレクトリを作成し、Tomcat ユーザーに書き込み権限を付与しておく。

```bash
# Tomcat10 (apt インストール版) を使う場合
sudo mkdir -p /var/lib/tomcat10/atrs-reports/reservation
sudo chown tomcat:tomcat /var/lib/tomcat10/atrs-reports -R

# または /atrs 配下をそのまま使う場合
sudo mkdir -p /atrs/reports/reservation
sudo chown tomcat:tomcat /atrs -R
```

* この手順を行わないと、起動時に以下のエラーで失敗する：

  ```
  java.nio.file.FileSystemException: /atrs: Read-only file system
  ```

#### 6.2.2 デプロイ手順

##### Option A: apt インストール版 Tomcat10

```bash
# 1. 古いアプリケーションをアンデプロイ
sudo rm -rf /var/lib/tomcat10/webapps/atrs*

# 2. 新 WAR を配置
sudo cp atrs-web/target/atrs-web-*.war /var/lib/tomcat10/webapps/atrs.war

# 3. Tomcat 再起動
sudo systemctl restart tomcat10
```

##### Option B: ソース（/opt/tomcat）インストール版

```bash
# 1. 古いアプリケーションをアンデプロイ
sudo rm -rf /opt/tomcat/webapps/atrs*

# 2. 新 WAR を配置
sudo cp atrs-web/target/atrs-web-*.war /opt/tomcat/webapps/atrs.war

# 3. Tomcat 再起動
sudo systemctl restart tomcat
```

* アンデプロイ：古い WAR と展開ディレクトリを完全に削除
* 配置：生成済み WAR を `/webapps/atrs.war` としてコピー
* 再起動：Tomcat が自動で展開・起動する

---

### 6.3 起動確認

1. **Tomcat ステータス確認**

   ```bash
   sudo systemctl status tomcat10   # または tomcat
   ```

   `active (running)` が表示されていることを確認。

2. **ログチェック**
   最新のエラー・例外が出ていないか確認。

   ```bash
   sudo tail -n 50 /var/log/tomcat10/catalina.out
   # または
   sudo journalctl -u tomcat10 -f
   ```

3. **ブラウザ操作テスト**

   ```
   http://<ホスト名またはIP>:8080/atrs/
   ```

   * 会員登録 → ログイン
   * 空席照会 → 便予約 の一連フローを実行し、画面遷移・DB へのレコード登録を確認

---

### 6.4 自動テスト実行（オプション）

テストスイートを実行して回帰検証を行う。

```bash
mvn test
```

* テストが失敗した場合は、SQL スクリプトとテストコード間の不整合を疑い、必要に応じて修正。

---

**この章のゴール**

* WAR ファイルを Tomcat にデプロイし、アプリケーションが書き込み権限付きディレクトリを正しく使って起動
* ログにエラーがなく、UI 操作フローが正常に動作する


---


## 7. ソースコード取得

### 7.1 作業ディレクトリ準備

```bash
cd ~
mkdir -p workspace/atrs
cd workspace/atrs
````

### 7.2 リポジトリクローン

```bash
git clone --branch 1.11.0.RELEASE https://github.com/Macchinetta/atrs.git
cd atrs
```

### 7.3 モジュール構成確認

```bash
ls -1
# atrs-domain/
# atrs-env/
# atrs-initdb/
# atrs-web/
# pom.xml
```

### 7.4 Git 状態チェック

```bash
git status    # “On branch 1.11.0.RELEASE” を確認
git rev-parse HEAD  # コミットハッシュを控える
```

---

## 8. データベース接続設定

### 8.1 PostgreSQL へ接続

```bash
psql -U postgres -d postgres
```

### 8.2 ATRS 用 DB／ユーザー作成

```sql
-- PostgreSQL は IF NOT EXISTS 非対応のため、直接作成
CREATE DATABASE atrs WITH ENCODING='UTF8';
CREATE USER atrs_user WITH PASSWORD 'atrs_pass';
GRANT ALL PRIVILEGES ON DATABASE atrs TO atrs_user;
\q
```

### 8.3 Spring 設定反映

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

### 9.1 SQL スクリプト実行

```bash
cd atrs-initdb
mvn clean sql:execute -P integration-test-postgres 2>&1 | tee migrate.log
```

### 9.2 実行ログ確認

```bash
grep "BUILD SUCCESS" migrate.log
```

### 9.3 テーブル一覧／データ件数チェック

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
```

* `clean`：前回ビルド成果物を削除
* `package`：全モジュールをコンパイル・パッケージ
* `-DskipTests`：テストを飛ばしてビルド時間を短縮

### 10.2 成果物確認

```bash
ls atrs-web/target
# → atrs-web-1.11.0.RELEASE.war が出力されること
```

* WAR ファイルが生成されていれば成功
* 見当たらない場合は Maven ログの ERROR を確認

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
* ERROR や SEVERE 行がないか要チェック

---

## 12. 起動確認

### 12.1 ブラウザからアクセス

```
http://<サーバーIP>:8080/atrs/
```

* トップページが正常に表示されること

### 12.2 基本機能テスト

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

---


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

