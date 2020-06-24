You can generate database schema for registered entities. Use Orm.GenerateSchema method:
```go
// create connection and orm
pgxConnection, _ := pgx.Connect(context.Background(), os.Getenv("DB"))
d3orm := orm.NewOrm(d3pgx.NewPgxDriver(pgxConnection))

// register entities
_ = d3orm.Register(&entity1{}, &entity2{})
// generate schema sql - DDL commands
sql, _ := d3orm.GenerateSchema()

// exec schema sql for creating tables and indexes
_, _ = pgxConnection.Exec(context.Background(), sql)
```
