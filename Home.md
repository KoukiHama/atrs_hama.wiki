Welcome to the atrs_hama wiki!

# Native install postgresql

```
# apt-get update
# apt install gcc make zlib1g-dev libreadline-dev pkg-config libicu-dev bison flex 
```

```
$ sudo su -
# useradd -m -d /home/postgres postgres
# passwd postgres

exit
```

```
$ make #コンパイル
$ su
# make install #インストール

$ export PATH=/usr/local/pgsql/bin:$PATH #PATHの設定
```

```
$ export PATH=$HOME/sw360postgres/bin:$PATH
$ export PGDATA=$HOME/greensoftware_ex/atrs_db_postgres
```

```
$  initdb -D /home/kouki/greensoftware_ex/atrs_db_postgres --no-localea  #クラスタ作成

$  pg_ctl -D /home/kouki/greensoftware_ex/atrs_db_postgres -l logfile start  #起動を実行

 psql -U kouki -d postgres 

 postgres=# CREATE ROLE postgres WITH LOGIN PASSWORD 'postgres';
 postgres=# ALTER ROLE postgres WITH SUPERUSER;
 postgres=# \q


$ pg_ctl -D /home/kouki/greensoftware_ex/atrs_db_postgres -l logfile stop

```

```
/data/postgresql.conf と　 /data/pg_hba.conf　を適切に設定（以下はテスト用の例）

postgresql.conf
listen_addresses = '*'        # what IP address(es) to listen on;
IPv4アドレス

pg_hba.conf
host    all             all             0.0.0.0/0            trust
PostgreSQL再起動
```