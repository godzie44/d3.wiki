D3 use wrappers on existing databases drivers. Currently, available pgx driver for postgres.
This is example of creating driver:

```go
pgxConnection, _ := pgx.Connect(context.Background(), os.Getenv("DB"))
d3Driver := d3pgx.NewPgxDriver(pgxConnection)
```
