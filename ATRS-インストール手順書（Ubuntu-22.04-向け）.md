
# ATRS インストール手順書（Ubuntu 22.04 LTS）

以下では、Ubuntu 22.04 LTS 上に ATRS を初期構築し、Web ブラウザから利用可能な状態まで導入する「前半パート」をまとめています。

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

| コンポーネント      | バージョン            | 備考                             |
|---------------------|-----------------------|----------------------------------|
| OS                  | Ubuntu 22.04 LTS      | —                                |
| Java VM             | OpenJDK 17            | `apt install openjdk-17-jdk`     |
| Maven               | 3.8.6                 | `apt install maven`              |
| Git                 | 任意                  | `apt install git`                |
| Tomcat              | 10.1.x                | `apt install tomcat10`           |
| PostgreSQL          | 17.5（ソースビルド）  | 以下でソースからインストール     |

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



## 7. ソースコード取得

1. **作業ディレクトリ準備**  

　　```bash
   cd ~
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
   sudo -u postgres psql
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


## 10. アプリケーションビルド

### 10.1 ビルドコマンド

```bash
# プロジェクトルートへ移動
cd ~/workspace/atrs/atrs

# テストスキップかつクリーンビルド
mvn clean package -DskipTests
</code></pre>
<ul>
<li>
<p><code inline="">clean</code>：前回ビルド成果物を削除</p>
</li>
<li>
<p><code inline="">package</code>：各モジュールをコンパイル・パッケージ</p>
</li>
<li>
<p><code inline="">-DskipTests</code>：テストを飛ばしてビルド時間を短縮</p>
</li>
</ul>
<h4>10.2 成果物確認</h4>
<pre><code class="language-bash">ls atrs-web/target
# → atrs-web-1.11.0.RELEASE.war が出力されること
</code></pre>
<ul>
<li>
<p>WAR ファイルが生成されていれば成功</p>
</li>
<li>
<p>見当たらない場合は Maven ログの <code inline="">ERROR</code> を確認</p>
</li>
</ul>
<hr>
<h3>11. Tomcat へのデプロイ</h3>
<h4>11.1 既存アプリ停止＆削除</h4>
<pre><code class="language-bash">sudo systemctl stop tomcat10
sudo rm -rf /var/lib/tomcat10/webapps/atrs*
</code></pre>
<ul>
<li>
<p>古い WAR と展開済みディレクトリを完全にクリア</p>
</li>
</ul>
<h4>11.2 WAR 配置</h4>
<pre><code class="language-bash">sudo cp ~/workspace/atrs/atrs-web/target/atrs-web-1.11.0.RELEASE.war \
         /var/lib/tomcat10/webapps/atrs.war
</code></pre>
<ul>
<li>
<p>配置後、Tomcat が自動で WAR を展開</p>
</li>
</ul>
<h4>11.3 Tomcat 起動＆状態確認</h4>
<pre><code class="language-bash">sudo systemctl start tomcat10
sudo systemctl status tomcat10
</code></pre>
<ul>
<li>
<p><code inline="">active (running)</code> が表示されれば起動成功</p>
</li>
</ul>
<h4>11.4 デプロイログ確認</h4>
<pre><code class="language-bash"># リアルタイムログ監視
sudo journalctl -u tomcat10 -f --since "1 minute ago"

# Catalina.out の最新ログを確認
sudo tail -n 50 /var/log/tomcat10/catalina.out
</code></pre>
<ul>
<li>
<p><code inline="">ServletRegistrationBean</code> の INFO が出力されていること</p>
</li>
<li>
<p><code inline="">ERROR</code> や <code inline="">SEVERE</code> 行がないか要チェック</p>
</li>
</ul>
<hr>
<h3>12. 起動確認</h3>
<h4>12.1 ブラウザからアクセス</h4>
<pre><code>http://&lt;サーバーIP&gt;:8080/atrs/
</code></pre>
<ul>
<li>
<p>トップページが正常に表示されること</p>
</li>
</ul>
<h4>12.2 基本機能テスト</h4>

No. | 操作 | 期待結果
-- | -- | --
1 | 会員登録 | 登録完了メッセージが表示
2 | ログイン | ユーザー名が画面上部に表示
3 | 空席照会 | 検索結果がリスト表示
4 | フライト選択 → 予約確定 | 「予約が完了しました」と表示
5 | マイページ | 予約一覧が正しく表示


<h4>12.3 データベースチェック</h4>
<pre><code class="language-bash"># 最新会員を確認
sudo -u postgres psql -d atrs -c \
  "SELECT customer_no, kanji_family_name FROM MEMBER ORDER BY customer_no DESC LIMIT 1;"

# 予約テーブル確認
sudo -u postgres psql -d atrs -c \
  "SELECT * FROM RESERVATION WHERE customer_no = '&lt;顧客No&gt;';"
</code></pre>
<ul>
<li>
<p>MEMBER テーブルにレコードが存在</p>
</li>
<li>
<p>RESERVATION / RESERVE_FLIGHT にデータが入っている</p>
</li>
</ul>
<h4>12.4 ログ最終確認</h4>
<pre><code class="language-bash"># Tomcat に例外がないか
sudo grep -i exception /var/log/tomcat10/catalina.out

# PostgreSQL にエラーがないか
sudo grep -i error /var/log/postgresql/postgresql-17.5-main.log
</code></pre>
<ul>
<li>
<p>両ログとも致命的なエラー／例外が出ていなければ完了</p>
</li>
</ul>
<pre><code></code></pre></body></html><!--EndFragment-->
</body>
</html>
