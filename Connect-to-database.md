D3 uses wrappers on existing database drivers. Currently, available [pgx](https://github.com/jackc/pgx) driver for Postgres. 

This is an example of creating a driver:

```go
pgxConnection, err := pgx.Connect(context.Background(), os.Getenv("DB"))
if err != nil {
    log.Fatal(err)
}
d3Driver := d3pgx.NewPgxDriver(pgxConnection)
```
