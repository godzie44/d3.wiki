D3 use wrappers on existing databases drivers. Currently, available pgx driver for postgres.
This is example of creating driver:

```go
pgxConnection, err := pgx.Connect(context.Background(), os.Getenv("DB"))
if err != nil {
    log.Fatal(err)
}
d3Driver := d3pgx.NewPgxDriver(pgxConnection)
```
