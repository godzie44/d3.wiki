
Here is a simple example of usage:

0. Install d3
```go
    go get -u github.com/godzie44/d3/...
```
1. Create entity, and generate code with d3 command (d3 < file >.go or d3 < directory >).
```go
import (
	"context"
	"database/sql"
	d3pgx "github.com/godzie44/d3/adapter/pgx"
	"github.com/godzie44/d3/orm"
	"github.com/jackc/pgx/v4/pgxpool"
)

//d3:entity
//d3_table:user
type user struct {
    id     sql.NullInt32      `d3:"pk:auto"`
    name   string 
}
```
2. Create db connection, orm instance, register entities.
```go
cfg, err := pgxpool.ParseConfig(os.Getenv("DB"))
if err != nil {
	log.Fatal(err.Error())
}
driver, err := d3pgx.NewPgxPoolDriver(cfg)
if err != nil {
	log.Fatal(err.Error())
}
defer driver.Close()

d3orm := orm.New(driver)
if err = d3orm.Register((*user)(nil)); err != nil {
    log.Fatal(err)
}
```
3. Create a session and repository.
```go
ctx := d3orm.CtxWithSession(context.Background())
userRepository, err := d3orm.MakeRepository((*user)(nil))
if err != nil {
    log.Fatal(err)
}
```
4. Find an existing user by id.
```go
query := userRepository.Select().AndWhere("id", "=", 1)
existingUser, err := userRepository.FindOne(ctx, query)
if err != nil {
    log.Fatal(err)
}
```
5. Update entity. Create a new entity after.
```go
existingUser.name = "new name"

newUser := &user{name: "new user"}
userRepository.Persists(ctx, newUser)
```
6. Flush all changes to the database.
```go
if err = orm.Session(ctx).Flush(); err != nil {
    log.Fatal(err)
}
```