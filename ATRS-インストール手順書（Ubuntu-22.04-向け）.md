<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ATRS インストール手順書（Ubuntu 22.04 向け）</h1>
<p>以下では、付属の「ATRS サンプルアプリケーションマニュアル」  に準拠しつつ、Ubuntu 22.04 環境で ATRS を動作させるための手順をまとめる。</p>
<hr>
<h2>1. 目的</h2>
<p>本手順書は、Ubuntu 22.04 LTS 上に ATRS（Airline Ticket Reservation System）を構築し、<br>
Web ブラウザから利用可能な状態まで導入することを目的とする。</p>
<hr>
<h2>2. 対象読者</h2>
<ul>
<li>
<p>Linux（Ubuntu）でサーバ運用やアプリケーション開発を行った経験がある方</p>
</li>
<li>
<p>Java／Spring／Maven／Tomcat の基本操作が理解できる方</p>
</li>
<li>
<p>SQL（PostgreSQL）やコマンドラインツールの利用に慣れている方</p>
</li>
</ul>
<hr>
<h2>3. 動作確認環境</h2>
<p>ATRS マニュアルの「動作確認環境」を Ubuntu に置き換えた想定例。</p>

項目 | バージョン | 備考
-- | -- | --
OS | Ubuntu 22.04 LTS | 任意の Linux ディストリビューション可
Java VM | OpenJDK 17 | Macchinetta ガイドラインでは 17.0.9／21.0.1
Tomcat | 10.1.x | apt の tomcat10 パッケージを利用
PostgreSQL | 15.4 | apt の postgresql-15
Maven | 3.8.6 | apt の maven または手動インストール
IDE（任意） | Spring Tool Suite 4 / Eclipse | GUI による開発・デプロイ作業を行う場合


<hr>
<h2>4. 前提条件</h2>
<ul>
<li>
<p>Ubuntu 22.04 がインストール済み</p>
</li>
<li>
<p>ネットワークから以下のリポジトリにアクセス可能</p>
<ul>
<li>
<p>Maven セントラル（<a href="https://repo.maven.apache.org/maven2/%EF%BC%89">https://repo.maven.apache.org/maven2/）</a> </p>
</li>
<li>
<p>GitHub（ATRS ソース／BellSoft Liberica JRE ダウンロード）</p>
</li>
</ul>
</li>
<li>
<p><code inline="">sudo</code> でパッケージ管理およびサービス制御が可能</p>
</li>
</ul>
<hr>
<h2>5. パッケージインストール</h2>
<pre><code class="language-bash"># 1) パッケージリスト更新
sudo apt update

# 2) 基本ソフトウェア一括インストール
sudo apt install -y \
  openjdk-17-jdk \
  maven \
  git \
  tomcat10 \
  postgresql-15 \
  postgresql-client-15

# 3) サービス起動と自動起動設定
sudo systemctl enable --now postgresql
sudo systemctl enable --now tomcat10
</code></pre>
<ul>
<li>
<p><code inline="">openjdk-17-jdk</code>: Java 17 実行環境 </p>
</li>
<li>
<p><code inline="">tomcat10</code>: Tomcat 10.1.x をシステムサービスとして利用</p>
</li>
<li>
<p><code inline="">postgresql-15</code>: PostgreSQL 15.4 をサーバ／クライアントともにインストール</p>
</li>
</ul>
<hr>
<h2>6. ソースコード取得</h2>
<pre><code class="language-bash"># ワークディレクトリを用意
cd ~
git clone --branch 1.11.0.RELEASE https://github.com/Macchinetta/atrs.git
cd atrs
</code></pre>
<ul>
<li>
<p>ブランチ <code inline="">1.11.0.RELEASE</code> をクローン</p>
</li>
<li>
<p>プロジェクト構成は以下のとおり </p>
<ul>
<li>
<p><code inline="">atrs-domain</code></p>
</li>
<li>
<p><code inline="">atrs-web</code></p>
</li>
<li>
<p><code inline="">atrs-env</code></p>
</li>
<li>
<p><code inline="">atrs</code>（親 POM）</p>
</li>
<li>
<p><code inline="">atrs-initdb</code></p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>7. データベース設定</h2>
<h3>7.1 PostgreSQL 初期ユーザー／DB 作成</h3>
<pre><code class="language-bash"># postgres ユーザーに切替
sudo -u postgres psql &lt;&lt; 'EOSQL'
-- 1. ATRS 用データベース作成（UTF8）
CREATE DATABASE atrs WITH ENCODING='UTF8';

-- 2. 接続用ユーザー作成／権限付与
CREATE USER atrs_user WITH PASSWORD 'atrs_pass';
GRANT ALL PRIVILEGES ON DATABASE atrs TO atrs_user;
EOSQL
</code></pre>
<ul>
<li>
<p>デフォルトの <code inline="">postgres</code> superuser から接続して DB を用意</p>
</li>
<li>
<p>アプリケーションは <code inline="">atrs_user</code> で接続する想定</p>
</li>
</ul>
<hr>
<h3>7.2 Spring DataSource 設定反映</h3>
<p><code inline="">atrs-env</code> モジュールにあるプロパティを修正して、上記ユーザー情報を反映する。</p>
<pre><code class="language-diff">--- atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties.orig
+++ atrs-env/src/main/resources/META-INF/spring/atrs-infra.properties
@@
-database.url=jdbc:postgresql://127.0.0.1:5432/atrs
-database.username=postgres
-database.password=postgres
+database.url=jdbc:postgresql://127.0.0.1:5432/atrs
+database.username=atrs_user
+database.password=atrs_pass
</code></pre>
<hr>
<h2>8. スキーマ作成とテストデータ投入</h2>
<p>Maven の <code inline="">sql-maven-plugin</code> を用いて、DDL／DML を自動実行する。</p>
<pre><code class="language-bash">cd atrs/atrs-initdb
# PostgreSQL 用プロファイルを有効にして実行
mvn clean sql:execute -P integration-test-postgres
</code></pre>
<ul>
<li>
<p><code inline="">00000_drop_all_tables.sql</code> で既存テーブルを削除</p>
</li>
<li>
<p><code inline="">00100_create_all_tables.sql</code> でテーブル定義</p>
</li>
<li>
<p><code inline="">002xx_*.sql</code> でテストデータ投入 </p>
</li>
<li>
<p>「statements executed successfully」 が出力され、最後に <code inline="">BUILD SUCCESS</code> となることを確認</p>
</li>
</ul>
<hr>
<h2>9. アプリケーションビルド</h2>
<pre><code class="language-bash">cd ~/atrs
# テスト除外で素早くビルド
mvn clean package -DskipTests
</code></pre>
<ul>
<li>
<p>親 POM で各モジュールを一括ビルド</p>
</li>
<li>
<p>WAR ファイルは <code inline="">atrs-web/target/atrs-web-1.11.0.RELEASE.war</code> に生成</p>
</li>
</ul>
<hr>
<h2>10. Tomcat へのデプロイ</h2>
<ol>
<li>
<p>既存の <code inline="">atrs</code> アプリを停止・削除</p>
<pre><code class="language-bash">sudo systemctl stop tomcat10
sudo rm -rf /var/lib/tomcat10/webapps/atrs*
</code></pre>
</li>
<li>
<p>WAR 配置</p>
<pre><code class="language-bash">sudo cp atrs/atrs-web/target/atrs-web-1.11.0.RELEASE.war /var/lib/tomcat10/webapps/atrs.war
</code></pre>
</li>
<li>
<p>Tomcat 起動</p>
<pre><code class="language-bash">sudo systemctl start tomcat10
</code></pre>
</li>
<li>
<p>デプロイログ確認</p>
<pre><code class="language-bash">sudo journalctl -u tomcat10 -f
</code></pre>
</li>
</ol>
<hr>
<h2>11. 起動確認</h2>
<p>ブラウザから以下にアクセスし、TOP 画面が表示されれば成功。</p>
<pre><code>http://&lt;UbuntuサーバのIP&gt;:8080/atrs/
</code></pre>
<ul>
<li>
<p>会員登録、ログイン、空席照会、予約の一連フローが正常に動作することを確認</p>
</li>
<li>
<p>エラー時は <code inline="">/var/log/tomcat10/catalina.out</code> を参照し、Spring の例外ログをチェック</p>
</li>
</ul>
<hr>
<p>以上で Ubuntu 環境への ATRS インストールは完了。<br>
不明点や障害があれば、Tomcat／PostgreSQL のログや Maven 実行ログを参照して原因を絞り込んでください。</p></body></html><!--EndFragment-->
</body>
</html># ATRS インストール手順書（Ubuntu 22.04 向け）

以下では、付属の「ATRS サンプルアプリケーションマニュアル」  に準拠しつつ、Ubuntu 22.04 環境で ATRS を動作させるための手順をまとめる。

---

## 1. 目的

本手順書は、Ubuntu 22.04 LTS 上に ATRS（Airline Ticket Reservation System）を構築し、
Web ブラウザから利用可能な状態まで導入することを目的とする。

---

## 2. 対象読者

* Linux（Ubuntu）でサーバ運用やアプリケーション開発を行った経験がある方
* Java／Spring／Maven／Tomcat の基本操作が理解できる方
* SQL（PostgreSQL）やコマンドラインツールの利用に慣れている方

---

## 3. 動作確認環境

ATRS マニュアルの「動作確認環境」を Ubuntu に置き換えた想定例。

| 項目         | バージョン                         | 備考                                  |
| ---------- | ----------------------------- | ----------------------------------- |
| OS         | Ubuntu 22.04 LTS              | 任意の Linux ディストリビューション可              |
| Java VM    | OpenJDK 17                    | Macchinetta ガイドラインでは 17.0.9／21.0.1  |
| Tomcat     | 10.1.x                        | apt の `tomcat10` パッケージを利用           |
| PostgreSQL | 15.4                          | apt の `postgresql-15`               |
| Maven      | 3.8.6                         | apt の `maven` または手動インストール           |
| IDE（任意）    | Spring Tool Suite 4 / Eclipse | GUI による開発・デプロイ作業を行う場合               |

---

## 4. 前提条件

* Ubuntu 22.04 がインストール済み
* ネットワークから以下のリポジトリにアクセス可能

  * Maven セントラル（[[https://repo.maven.apache.org/maven2/）](https://repo.maven.apache.org/maven2/%EF%BC%89)](https://repo.maven.apache.org/maven2/）)&#x20;
  * GitHub（ATRS ソース／BellSoft Liberica JRE ダウンロード）
* `sudo` でパッケージ管理およびサービス制御が可能

---

## 5. パッケージインストール

```bash
# 1) パッケージリスト更新
sudo apt update

# 2) 基本ソフトウェア一括インストール
sudo apt install -y \
  openjdk-17-jdk \
  maven \
  git \
  tomcat10 \
  postgresql-15 \
  postgresql-client-15

# 3) サービス起動と自動起動設定
sudo systemctl enable --now postgresql
sudo systemctl enable --now tomcat10
```

* `openjdk-17-jdk`: Java 17 実行環境&#x20;
* `tomcat10`: Tomcat 10.1.x をシステムサービスとして利用
* `postgresql-15`: PostgreSQL 15.4 をサーバ／クライアントともにインストール

---

## 6. ソースコード取得

```bash
# ワークディレクトリを用意
cd ~
git clone --branch 1.11.0.RELEASE https://github.com/Macchinetta/atrs.git
cd atrs
```

* ブランチ `1.11.0.RELEASE` をクローン
* プロジェクト構成は以下のとおり&#x20;

  * `atrs-domain`
  * `atrs-web`
  * `atrs-env`
  * `atrs`（親 POM）
  * `atrs-initdb`

---

## 7. データベース設定

### 7.1 PostgreSQL 初期ユーザー／DB 作成

```bash
# postgres ユーザーに切替
sudo -u postgres psql << 'EOSQL'
-- 1. ATRS 用データベース作成（UTF8）
CREATE DATABASE atrs WITH ENCODING='UTF8';

-- 2. 接続用ユーザー作成／権限付与
CREATE USER atrs_user WITH PASSWORD 'atrs_pass';
GRANT ALL PRIVILEGES ON DATABASE atrs TO atrs_user;
EOSQL
```

* デフォルトの `postgres` superuser から接続して DB を用意
* アプリケーションは `atrs_user` で接続する想定

---

### 7.2 Spring DataSource 設定反映

`atrs-env` モジュールにあるプロパティを修正して、上記ユーザー情報を反映する。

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

Maven の `sql-maven-plugin` を用いて、DDL／DML を自動実行する。

```bash
cd atrs/atrs-initdb
# PostgreSQL 用プロファイルを有効にして実行
mvn clean sql:execute -P integration-test-postgres
```

* `00000_drop_all_tables.sql` で既存テーブルを削除
* `00100_create_all_tables.sql` でテーブル定義
* `002xx_*.sql` でテストデータ投入&#x20;
* 「statements executed successfully」 が出力され、最後に `BUILD SUCCESS` となることを確認

---

## 9. アプリケーションビルド

```bash
cd ~/atrs
# テスト除外で素早くビルド
mvn clean package -DskipTests
```

* 親 POM で各モジュールを一括ビルド
* WAR ファイルは `atrs-web/target/atrs-web-1.11.0.RELEASE.war` に生成

---

## 10. Tomcat へのデプロイ

1. 既存の `atrs` アプリを停止・削除

   ```bash
   sudo systemctl stop tomcat10
   sudo rm -rf /var/lib/tomcat10/webapps/atrs*
   ```
2. WAR 配置

   ```bash
   sudo cp atrs/atrs-web/target/atrs-web-1.11.0.RELEASE.war /var/lib/tomcat10/webapps/atrs.war
   ```
3. Tomcat 起動

   ```bash
   sudo systemctl start tomcat10
   ```
4. デプロイログ確認

   ```bash
   sudo journalctl -u tomcat10 -f
   ```

---

## 11. 起動確認

ブラウザから以下にアクセスし、TOP 画面が表示されれば成功。

```
http://<UbuntuサーバのIP>:8080/atrs/
```

* 会員登録、ログイン、空席照会、予約の一連フローが正常に動作することを確認
* エラー時は `/var/log/tomcat10/catalina.out` を参照し、Spring の例外ログをチェック

---

以上で Ubuntu 環境への ATRS インストールは完了。
不明点や障害があれば、Tomcat／PostgreSQL のログや Maven 実行ログを参照して原因を絞り込んでください。