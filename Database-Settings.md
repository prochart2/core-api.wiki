# Heroku & Postges

1. Addon を追加
2. 以下のように Heroku 側の環境変数を編集
   Postgres | Heroku
   --- | ---
   Host | PG.HOST
   Database | PG.DBNAME
   User | PG.USER
   Port | PG.PORT
   Password | PG.PASSWORD

参考：
- https://www.postgresql.jp/document/pg653doc/j/programmer/x6084.htm
- https://sebenkyo.com/2020/11/05/post-1615/