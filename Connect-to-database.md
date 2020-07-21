D3 uses wrappers on existing database drivers. Currently, available two PostgreSQL drivers, based on [pgx](https://github.com/jackc/pgx). For a single connection and for the connection pool. 

This is an example of creating a drivers:

```go
// single connection
cfg, err := pgx.ParseConfig(os.Getenv("DB"))
if err != nil {
    log.Fatal(err)
}

driver, err := d3pgx.NewPgxDriver(cfg)
if err != nil {
    log.Fatal(err)
}

// connection pool
cfg, err := pgxpool.ParseConfig(os.Getenv("DB"))
if err != nil {
	log.Fatal(err.Error())
}

driver, err := d3pgx.NewPgxPoolDriver(cfg)
if err != nil {
	log.Fatal(err.Error())
}
```
