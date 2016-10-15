## NOTE
If pg has already been set up but the cloud 9 workspace is shut down, you need to manually start pg.

`sudo service postgresql start`

# Setup
`rvm install ruby-2.2.5`

`gem install rails -v 4.2.6`

###Postgres
Pg 9.3 is installed by default but won't work. Remove it first, then install 9.5

`sudo apt-get purge postgresql-9.3 <any other 9.3 related packages>`

```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" >> /etc/apt/sources.list.d/pgdg.list'
wget -q https://www.postgresql.org/media/keys/ACCC4CF8.asc -O - | sudo apt-key add -
```

Make sure `/etc/postgresql/9.5/main/postgresql.conf` has the following:

```
listen_addresses = '*'
port = 5432
```

You need to manually start pg

`sudo service postgresql start`

Go into pg and create a role the default `ubuntu` user

```
sudo su - postgres
psql
create user ubuntu superuser password '<whatever you want>'
alter role ubuntu createrole;
alter role ubuntu createdb;
```

Now update your `database.yml` to have this username, password, as well as the host IP for cloud 9

```
default: &default
  adapter: postgresql
  pool: 3
  timeout: 5000
  username: ubuntu
  password: <password>
  host:     <%= ENV['IP'] %>
```

Cloud 9 sets up postgres to use `SQL_ASCII` as the encoding of the template. We need to change that to `UTF8`

```
postgres=# UPDATE pg_database SET datistemplate = FALSE WHERE datname = 'template1';
postgres=# DROP DATABASE template1;
postgres=# CREATE DATABASE template1 WITH TEMPLATE = template0 ENCODING = 'UNICODE';
postgres=# UPDATE pg_database SET datistemplate = TRUE WHERE datname = 'template1';
postgres=# \c template1
postgres=# VACUUM FREEZE;
postgres=# \q
```

Have rake create your databases and see if it works

`rake db:setup`
