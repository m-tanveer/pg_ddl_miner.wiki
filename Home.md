
`create database demodb;`


``
postgres=> CREATE DATABASE demodb;
CREATE DATABASE
Time: 490.028 ms


postgres=> \c demodb
psql (12.2, server 9.6.17)
SSL connection (protocol: TLSv1.2, cipher: ECDHE-RSA-AES256-GCM-SHA384, bits: 256, compression: off)
You are now connected to database "demodb" as user "mtanveer".


demodb=> \i ddl_logging.sql
CREATE TABLE
Time: 78.032 ms
CREATE FUNCTION
Time: 43.309 ms
CREATE FUNCTION
Time: 29.674 ms
CREATE FUNCTION
Time: 28.828 ms
CREATE EVENT TRIGGER
Time: 30.500 ms
CREATE EVENT TRIGGER
Time: 29.188 ms
CREATE EVENT TRIGGER
Time: 28.913 ms



demodb=> select * from log_ddl ;
 id | tag | event | object_type | schema_name | object_name | object_identity | pid | txid | client_addr | username | time
----+-----+-------+-------------+-------------+-------------+-----------------+-----+------+-------------+----------+------
(0 rows)

Time: 29.889 ms
demodb=>
demodb=> CREATE TABLE t1(id int);
CREATE TABLE
Time: 40.847 ms
demodb=>
demodb=>
demodb=> select * from log_ddl ;
 id |     tag      |       event       | object_type | schema_name | object_name | object_identity |  pid  |  txid   | client_addr  | username |             time
----+--------------+-------------------+-------------+-------------+-------------+-----------------+-------+---------+--------------+----------+-------------------------------
  1 | CREATE TABLE | ddl_command_start | none        | none        | none        | none            | 25930 | 2311704 | 172.16.64.65 | mtanveer | 2020-05-10 21:33:16.404697+00
  2 | CREATE TABLE | ddl_command_end   | table       | public      | none        | public.t1       | 25930 | 2311704 | 172.16.64.65 | mtanveer | 2020-05-10 21:33:16.404697+00
(2 rows)

Time: 28.326 ms
demodb=>
demodb=> DROP TABLE t1 ;
DROP TABLE
Time: 36.753 ms
demodb=>
demodb=>
demodb=> select * from log_ddl ;
 id |     tag      |       event       | object_type | schema_name | object_name | object_identity |  pid  |  txid   | client_addr  |    username    |             time
----+--------------+-------------------+-------------+-------------+-------------+-----------------+-------+---------+--------------+----------------+-------------------------------
  1 | CREATE TABLE | ddl_command_start | none        | none        | none        | none            | 25930 | 2311704 | 172.16.64.65 | mtanveer       | 2020-05-10 21:33:16.404697+00
  2 | CREATE TABLE | ddl_command_end   | table       | public      | none        | public.t1       | 25930 | 2311704 | 172.16.64.65 | mtanveer       | 2020-05-10 21:33:16.404697+00
  3 | DROP TABLE   | ddl_command_start | none        | none        | none        | none            | 25930 | 2311705 | 172.16.64.65 | mtanveer       | 2020-05-10 21:33:31.904605+00
  4 | DROP TABLE   | sql_drop          | table       | public      | t1          | public.t1       | 25930 | 2311705 | 172.16.64.65 | master_preprod | 2020-05-10 21:33:31.904605+00
  5 | DROP TABLE   | sql_drop          | type        | public      | t1          | public.t1       | 25930 | 2311705 | 172.16.64.65 | master_preprod | 2020-05-10 21:33:31.904605+00
  6 | DROP TABLE   | sql_drop          | type        | public      | _t1         | public.t1[]     | 25930 | 2311705 | 172.16.64.65 | master_preprod | 2020-05-10 21:33:31.904605+00
(6 rows)


``