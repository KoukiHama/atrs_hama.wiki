# ATRS インストール手順書（Ubuntu 22.04 LTS／PostgreSQL版）

## 1. はじめに

### 1.1 本書の目的
ATRS（Air Ticket Reservation System）を Ubuntu 22.04 LTS 上で、PostgreSQL をバックエンドに稼働させるための一連の手順を示す。  
インストールからデプロイ、動作確認までをフェーズごとに整理し、迷わず実行できるようにまとめている。

### 1.2 対応バージョン
- **ATRS**：1.11.0.RELEASE  
- **OS**：Ubuntu 22.04 LTS  
- **Java**：OpenJDK 17  
- **Maven**：3.x 系  
- **PostgreSQL**：14.x（apt パッケージ版想定）  
- **Tomcat**：10.x 系  

※ バージョンを変更する場合は適宜パスやコマンドを読み替えること。

### 1.3 前提条件
- sudo 権限を持つユーザーで作業できる  
- インターネット接続が可能であること  
- 基本的な Linux コマンド操作（`cd`、`ls`、`vim`、`sudo` など）に習熟している  
- ファイアウォールやネットワーク制限で必要ポート（5432, 8080 など）が開放されている  

---  

## 2. 前提環境構築

Ubuntu 22.04 上で ATRS を動かすために必要な OS 更新および共通ツールの導入、Java/Maven/Git、Tomcat10 のインストールを行う。

### 2.1 OS 更新と共通ツール

#### コマンド
```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y build-essential curl
````

#### 各コマンドの意味

* `apt update`：パッケージリストを最新化
* `apt upgrade -y`：インストール済みパッケージのアップデートを自動承認
* `build-essential`：GCC／Make 等のビルドツール群
* `curl`：外部サイトからのファイル取得や API 呼び出し

---

### 2.2 Java／Maven／Git インストール

ATRS は Java 17＋Maven でビルドし、ソース管理には Git を使用する。

#### コマンド

```bash
sudo apt install -y openjdk-17-jdk maven git
```

#### 確認

```bash
java -version   # OpenJDK 17 が表示されること
mvn -version    # Maven 3.x 系が表示されること
git --version   # Git が正常に動作すること
```

---

### 2.3 Tomcat10 インストール

ATRS アプリケーションをデプロイするサーブレットコンテナとして Tomcat10 を用意する。
以下のいずれかの方法を選択する。

#### Option A: apt パッケージでインストール（簡易）

```bash
sudo apt install -y tomcat10
sudo systemctl enable --now tomcat10
```

* **確認**

  ```bash
  systemctl status tomcat10      # active (running) を確認
  curl -I http://localhost:8080  # HTTP/1.1 200 OK が返れば成功
  ```

#### Option B: ソース（バイナリ配布）からネイティブインストール

詳細手順は付録「Tomcat ネイティブインストール」を参照。

---

**この章のゴール**

* Ubuntu が最新状態
* `build-essential` と `curl` が導入済み
* Java 17／Maven／Git が利用可能
* Tomcat10 が稼働し、`http://localhost:8080` にアクセスできる

---

## 3. PostgreSQL インストール＆データベース準備

ATRS が利用する PostgreSQL を apt でインストールし、UTF-8 環境のデータベースと接続ユーザーを作成する。

### 3.1 PostgreSQL 本体とクライアントのインストール

```bash
sudo apt update
sudo apt install -y postgresql postgresql-client
````

* `postgresql`：サーバ本体
* `postgresql-client`：`psql` などのクライアントツール

---

### 3.2 サービス起動と自動起動設定

```bash
sudo systemctl enable --now postgresql
sudo systemctl status postgresql
```

* `enable`：OS 起動時にも自動で PostgreSQL を立ち上げ
* `status`：`active (running)` を確認

---

### 3.3 ATRS 用データベースの作成

PostgreSQL のデフォルトテンプレートが `SQL_ASCII` の場合、UTF-8 データベースを確実に作るために `template0` を指定する。

```bash
sudo -u postgres psql << 'EOF'
CREATE DATABASE atrs
  WITH
    ENCODING   = 'UTF8'
  , LC_COLLATE = 'en_US.UTF-8'
  , LC_CTYPE   = 'en_US.UTF-8'
  , TEMPLATE   = template0;
EOF
```

* **ENCODING**：データベースの文字エンコーディングを UTF-8 に固定
* **LC\_COLLATE / LC\_CTYPE**：ソート順・文字分類ロケール
* **TEMPLATE=template0**：既存テンプレートのエンコーディングに依存せず作成

---

### 3.4 接続ユーザー作成と権限付与

```bash
sudo -u postgres psql << 'EOF'
CREATE USER IF NOT EXISTS atrs_user
  WITH PASSWORD 'atrs_pass';

GRANT ALL PRIVILEGES ON DATABASE atrs TO atrs_user;
EOF
```

* `CREATE USER IF NOT EXISTS`：ユーザーがいなければ作成（再実行安全）
* `GRANT ALL PRIVILEGES`：接続・DDL・DML すべての権限を付与

---

### 3.5 接続確認

```bash
psql -U atrs_user -d atrs -h localhost -W -c "\dt"
```

* `\dt`：テーブル一覧 (空の状態) が表示されれば接続OK

---

**この章のゴール**

1. PostgreSQL サーバがインストールされ、稼働中
2. データベース `atrs` が UTF-8 で作成済み
3. ユーザー `atrs_user` に対して必要な権限が付与済み

---

## 4. アプリケーション設定変更

PostgreSQL 前提の ATRS では、Spring のデータソース設定だけを実運用環境に合わせて書き換えれば動作します。Maven の `integration-test-postgres` プロファイルはデフォルトで正しく設定済みのため、変更不要です。

---

### 4.1 Spring データソース設定

**対象ファイル**  
`atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties`

```diff
--- atrs-infra.properties.orig
+++ atrs-infra.properties
@@
-database.url=jdbc:postgresql://127.0.0.1:5432/atrs
-database.username=postgres
-database.password=postgres
+database.url=jdbc:postgresql://127.0.0.1:5432/atrs    # 既存のまま
+database.username=atrs_user                          # ← 作成したユーザー名に合わせる
+database.password=atrs_pass                          # ← 作成したパスワードに合わせる
````

* `database.url`／`driverClassName`／`database=POSTGRESQL` はそのままで OK
* `database.username` と `database.password` のみ環境に合わせて上書きする

---

### 4.2 Maven SQL プラグインプロファイル

**対象ファイル**
`atrs-initdb/pom.xml` の `<profiles>` セクション

```diff
--- pom.xml.orig
+++ pom.xml
@@ No changes required in integration-test-postgres profile
```

* `integration-test-postgres` プロファイルは最初から PostgreSQL 用に設定済み
* `mvn clean sql:execute -P integration-test-postgres` でスキーマ＆テストデータ投入が動作する

---

> これだけで、ATRS の起動時および CI／テスト実行時に PostgreSQL 接続設定が正しく反映される。

---

## 5. SQL スクリプト適用とエラー対処

ATRS のスキーマ定義およびテストデータ投入用 SQL を PostgreSQL 環境に一括適用し、よくあるエラーへの対処方法をまとめる。

---

### 5.1 Maven でまとめて適用

```bash
cd atrs-initdb
mvn clean sql:execute -P integration-test-postgres
````

* `clean`：前回のプラグインキャッシュや生成済み成果物をクリア
* `sql:execute`：`00000_…` → `00100_…` → `00250_…` と命名順に SQL スクリプトを実行
* `-P integration-test-postgres`：PostgreSQL 用プロファイルを指定

**正常完了条件**

```
[INFO] BUILD SUCCESS
```

---

### 5.2 実行ログとエラー検出

Maven 実行時にエラー行（`[ERROR]`）が出ていないか確認する。

```bash
mvn clean sql:execute -P integration-test-postgres 2>&1 | tee migrate.log
grep '\[ERROR\]' migrate.log
```

* エラーがひとつもヒットしなければ問題なし
* ヒットした場合は、該当スクリプトを修正して再度実行

---

### 5.3 よくあるエラーと対処

| エラーの種類            | 原因                                      | 対処方法                                                   |
| ----------------- | --------------------------------------- | ------------------------------------------------------ |
| 外部キー制約違反          | 先に子テーブルにデータが残っている                       | 1) スクリプト実行前に外部キーチェックを一時オフ<br>2) 正しい順序で DROP/CREATE を行う |
| 重複キー（PRIMARY KEY） | AUTO INCREMENT／シーケンス設定漏れ<br>再実行時に残データあり | 1) シーケンス／AUTO\_INCREMENT を付与<br>2) テーブルをまっさらにして再実行     |
| 文法エラー             | PostgreSQL 用構文（`CASCADE` や PL/pgSQL）が残存 | 問題の SQL ファイルを修正し、PostgreSQL 構文に合わせる                    |

#### 外部キー制約チェックの一時無効化

PostgreSQL では直接は提供されないが、一時的にテーブル間依存を排除したい場合は：

```sql
-- 全テーブルの外部キーを削除／再実行前に注意
ALTER TABLE child_table DROP CONSTRAINT child_table_parent_id_fkey;
-- 再実行後、必要に応じて再度 FOREIGN KEY を追加
```

> **Note:** PostgreSQL は MySQL のような `SET FOREIGN_KEY_CHECKS = 0;` 相当の一括オフ機能を持たないため、依存を外すには個別に制約を DROP／再定義する必要がある。

---

**この章のゴール**

* 全 SQL スクリプトがエラーなしで適用できる
* 発生し得る代表的なエラーとその対処手順を理解している

---

## 6. アプリケーションビルド＆デプロイ

スキーマ／テストデータ投入後、ATRS 本体をビルドし、Tomcat にデプロイして起動確認を行う。

---

### 6.1 Maven でアプリケーションビルド

```bash
# プロジェクトルートへ移動
cd ~/workspace/atrs/atrs

# テストをスキップしてクリーンビルド
mvn clean package -DskipTests
````

* `clean`：前章で生成された成果物を削除
* `package`：全モジュールをコンパイルし、`atrs-web/target/atrs-web-<version>.war` を生成
* `-DskipTests`：テストを飛ばしてビルド時間を短縮

**正常完了条件**

```
[INFO] BUILD SUCCESS
```

---

### 6.2 レポート出力ディレクトリ準備

ATRS 起動時にレポート用ディレクトリを自動生成しようとするが、デフォルトでは `/atrs` 配下が読み取り専用のケースがある。あらかじめ Tomcat ユーザーが書き込み可能なディレクトリを用意しておく。

```bash
# 例：apt インストール版 Tomcat10 を想定
sudo mkdir -p /var/lib/tomcat10/atrs-reports/reservation
sudo chown tomcat:tomcat /var/lib/tomcat10/atrs-reports -R
```

> これを実行しないと、起動時に
> `java.nio.file.FileSystemException: /atrs: Read-only file system`
> のエラーで失敗する。

---

### 6.3 Tomcat へのデプロイ

#### Option A: apt インストール版 Tomcat10

```bash
# 1. 既存アプリケーション削除
sudo systemctl stop tomcat10
sudo rm -rf /var/lib/tomcat10/webapps/atrs*

# 2. WAR を配置
sudo cp atrs-web/target/atrs-web-*.war /var/lib/tomcat10/webapps/atrs.war

# 3. Tomcat 再起動
sudo systemctl start tomcat10
```

#### Option B: ソース（/opt/tomcat）インストール版

```bash
# 1. 既存アプリ削除
sudo rm -rf /opt/tomcat/webapps/atrs*
# 2. WAR 配置
sudo cp atrs-web/target/atrs-web-*.war /opt/tomcat/webapps/atrs.war
# 3. Tomcat 再起動
sudo systemctl restart tomcat
```

* アンデプロイ：古い WAR と展開済ディレクトリを完全にクリア
* 配置：生成済 WAR を `/webapps/atrs.war` としてコピー
* 再起動：Tomcat が自動で展開・起動

---

### 6.4 起動確認

1. **Tomcat ステータス確認**

   ```bash
   sudo systemctl status tomcat10   # または tomcat
   ```

   * `active (running)` を確認

2. **ログチェック**

   ```bash
   sudo tail -n 50 /var/log/tomcat10/catalina.out
   ```

   * エラーや例外が出ていないことを確認

3. **ブラウザ操作テスト**

   ```
   http://<ホスト名またはIP>:8080/atrs/
   ```

   * 会員登録 → ログイン → 空席照会 → 便予約 の一連フローを実行し、画面遷移・DB へのレコード登録を確認

---

### 6.5 自動テスト実行（オプション）

```bash
mvn test
```

* テストが失敗した場合は、スクリプト／設定の不整合を疑い、必要に応じて修正。

---

**この章のゴール**

* WAR ファイルを Tomcat にデプロイし、アプリが正常に起動
* ログにエラーなく、UI 操作フローが期待どおり動作

---


## 7. ソースコード取得

ATRS 本体をビルド・デプロイするために、ソースリポジトリをローカルにクローンし、作業ディレクトリを整える。

---

### 7.1 作業ディレクトリ準備

```bash
cd ~
mkdir -p workspace/atrs
cd workspace/atrs
````

* `workspace/atrs` 以下に ATRS プロジェクトをまとめて管理する。

---

### 7.2 リポジトリクローン

```bash
git clone --branch 1.11.0.RELEASE https://github.com/Macchinetta/atrs.git
cd atrs
```

* `--branch 1.11.0.RELEASE` でリリースタグをチェックアウト。
* デフォルトは `master`（または `main`）なので、必ず指定のバージョンを取ってくる。

---

### 7.3 モジュール構成確認

```bash
ls -1
# atrs-domain/
# atrs-env/
# atrs-initdb/
# atrs-web/
# pom.xml
```

* 各モジュール (`-domain`, `-env`, `-initdb`, `-web`) が存在すること。
* ルートの `pom.xml` はマルチモジュール親 POM。

---

### 7.4 Git 状態チェック

```bash
git status
# -> "On branch 1.11.0.RELEASE" を確認

git rev-parse HEAD
# -> 現在チェックアウトしているコミットハッシュを控えておく
```

* 作業開始前にブランチ／コミットが正しいことを必ず確認。
* 以降の変更を元に戻す際や、不具合報告時に必要となる。

---

**この章のゴール**

* ATRS ソース一式が `workspace/atrs/atrs` 以下にクローンされている
* モジュール構成と Git ブランチ・コミットが正しく確認できた

---

## 8. データベース接続設定

ATRS アプリケーションが PostgreSQL に接続できるよう、データベースと接続ユーザーをセットアップし、Spring 側の設定を書き換える。

---

### 8.1 PostgreSQL にログイン

まずは `postgres` スーパーユーザーで psql を起動。

```bash
sudo -u postgres psql
````

* `sudo -u postgres`：OS 上の `postgres` ユーザーとしてコマンド実行。
* `psql`：PostgreSQL の対話型シェルが起動。

---

### 8.2 ATRS 用データベースとユーザー作成

デフォルトの `template1` が SQL\_ASCII だった場合を避けるため、`template0` から UTF-8 環境でデータベースを作成し、接続ユーザーに権限を付与する。

```sql
-- 1. ATRS 用データベースを UTF‐8 で作成
CREATE DATABASE atrs
  WITH
    ENCODING   = 'UTF8'
  , LC_COLLATE = 'en_US.UTF-8'
  , LC_CTYPE   = 'en_US.UTF-8'
  , TEMPLATE   = template0;

-- 2. 接続用ユーザー作成（再実行安全）
CREATE USER IF NOT EXISTS atrs_user
  WITH PASSWORD 'atrs_pass';

-- 3. 権限付与
GRANT ALL PRIVILEGES ON DATABASE atrs TO atrs_user;
```

* **ENCODING**／**LC\_COLLATE**／**LC\_CTYPE**：マルチバイト文字やソート順を確実に UTF-8／英語ロケールに設定。
* **TEMPLATE=template0**：既存テンプレートのエンコーディングに依存せずに作成。
* **CREATE USER IF NOT EXISTS**：同じコマンドを何度実行してもエラーにならない。
* **GRANT ALL PRIVILEGES**：データベースの DDL／DML／接続権限すべてをユーザーに付与。

終了したら…

```sql
\q
```

で psql を抜ける。

---

### 8.3 Spring プロパティ書き換え

ATRS が起動時に自動的にこの接続情報を読むよう、`atrs-infra.properties` のデータベース資格情報を更新する。

```diff
--- atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties.orig
+++ atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties
@@
-database.url=jdbc:postgresql://127.0.0.1:5432/atrs
-database.username=postgres
-database.password=postgres
+database.url=jdbc:postgresql://127.0.0.1:5432/atrs
+database.username=atrs_user    # PostgreSQL で作成したユーザー名
+database.password=atrs_pass    # 同じくパスワード
```

* **database.url**：ホスト／ポート／DB 名はそのまま。
* **database.username**／**password**：先ほどの `atrs_user`／`atrs_pass` に合わせる。

---

### 8.4 接続テスト

Spring アプリを起動せずに、`psql` で新しいユーザー権限を確認しておくと安心。

```bash
psql -U atrs_user -d atrs -h localhost -W -c "\dt"
```

* `\dt`：テーブル一覧（まだ空でもエラーにならなければ OK）。
* `-W`：パスワードプロンプトを表示。

---

**この章のゴール**

* `atrs` データベースが UTF-8 で作成されている
* `atrs_user` が DB 接続権限を持っている
* Spring の設定ファイルに正しいユーザー情報が反映されている
* psql で接続できることを確認できた

---

## 9. スキーマ作成とテストデータ投入

ATRS のテーブル定義（DDL）およびテストデータ（DML）を一括で適用し、エラーなく流し込む。

---

### 9.1 Maven プラグインで SQL 一括実行

```bash
cd atrs-initdb
mvn clean sql:execute -P integration-test-postgres
````

* `clean`：前回のプラグインキャッシュを削除し、クリーンな状態に。
* `sql:execute`：`00000_*` → `00100_*` → `00250_*` の順でスクリプトを実行。
* `-P integration-test-postgres`：PostgreSQL 用プロファイルを指定。

---

### 9.2 実行ログ確認とエラー対処

1. ビルド成功を確認

   ```
   [INFO] BUILD SUCCESS
   ```
2. エラー行だけ抽出

   ```bash
   mvn clean sql:execute -P integration-test-postgres 2>&1 | tee migrate.log
   grep '\[ERROR\]' migrate.log
   ```
3. よくあるエラーと対処

   * **外部キー制約違反**
     → `SET FOREIGN_KEY_CHECKS = 0;`（MySQL 用）ではなく、PostgreSQL はテーブル順序を守るか、 `DROP ... CASCADE` を利用済みなのでスクリプト順をそのまま使う。
   * **重複キーエラー**
     → 再実行前に `mvn clean` を実行してキャッシュをクリア。SQL ファイルの `CREATE TABLE IF NOT EXISTS`／`INSERT` 文を確認。
   * **文法エラー**
     → エラーメッセージ箇所を修正し、SQL ファイルを更新。

---

### 9.3 テーブル一覧とデータ件数のチェック

適用後、psql で主要テーブルが正しく作成・データ投入されたことを確認する。

```bash
# テーブル一覧
sudo -u postgres psql -d atrs -c "\dt"

# 代表的なテーブルの件数
sudo -u postgres psql -d atrs -c "SELECT COUNT(*) FROM MEMBER;"
sudo -u postgres psql -d atrs -c "SELECT COUNT(*) FROM FLIGHT;"
```

* `\dt`：スキーマ中のテーブル一覧が表示される。
* `COUNT(*)`：期待どおりのレコード数が返れば成功。

---

**この章のゴール**

* ATRS の全テーブルが作成されている
* テストデータが想定件数で投入されている
* エラー行が出力ログに含まれていない


---


