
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


