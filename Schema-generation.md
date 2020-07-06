You can generate database schema for registered entities. Use Orm.GenerateSchema method:
```go
// create connection and orm
pgxConnection, err := pgx.Connect(context.Background(), os.Getenv("DB"))
if err != nil {
    log.Fatal(err)
}
d3orm := orm.NewOrm(d3pgx.NewPgxDriver(pgxConnection))

// register entities
err = d3orm.Register(&entity1{}, &entity2{})
if err != nil {
    log.Fatal(err)
}
// generate schema sql - DDL commands
sql, err := d3orm.GenerateSchema()
if err != nil {
    log.Fatal(err)
}

// exec schema sql for creating tables and indexes
_, _ = pgxConnection.Exec(context.Background(), sql)
```
