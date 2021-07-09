# Q&A

**Question:** When I try to connect to database, I got this error in the error log:

```
> Connection to database failed: could not connect to server: No such file or directory
> Is the server running locally and accepting
> connections on Unix domain socket "/var/run/postgresql/.s.PGSQL.5432"?
> - Operation not permitted
```

Postgresql server is running, listens on the right port. I can connect with the same parameters without problem with psql.

**Answer:** Default socket path of libpq library and Postgresql client commands are different. The libpq library indicates you that is waiting a socket on the path, here, /var/run/postgresql/.s.PGSQL.5432 . To find the path of your Postgresql server, type

```
$ find / -name postgresql.conf
> /etc/postgresql/9.6/main/postgresql.conf
$ cat /etc/postgresql/9.6/main/postgresql.conf | grep unix_socket_directories
> unix_socket_directories = '/var/run/postgresql'
```
Then check what you have in this directory:

```
$ ls -al /var/run/postgresql
> drwxrwsr-x  3 postgres postgres  140 Jul  8 23:51 .
> drwxr-xr-x 29 root     root     1120 Jul  8 13:01 ..
> drwxr-s---  2 postgres postgres  160 Jul  9 00:14 9.6-main.pg_stat_tmp
> -rw-r--r--  1 postgres postgres    5 Jul  4 16:56 9.6-main.pid
> srwxrwxrwx  1 postgres postgres    0 Jul  8 23:26 .s.PGSQL.5433
> -rw-------  1 postgres postgres   71 Jul  8 23:26 .s.PGSQL.5433.lock
```
My server is listen on port 5433. Then my server socket is .s.PGSQL.5433. Make a symbolic link between this socket and the socket path of the libpq library:

```
$ ln -s /var/run/postgresql/.s.PGSQL.5433 /var/run/postgresql/.s.PGSQL.5432
```

Thank to this article on [Stack Overflow](https://stackoverflow.com/questions/5500332/cant-connect-the-postgresql-with-psycopg2) who pointed me out on the right direction.


