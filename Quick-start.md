
Here is simple example of usage:

0. Install d3
```go
    go get -u github.com/godzie44/d3
```
1. Create entity, and generate code with d3 command (d3 < file >.go or d3 < directory >).
```go
import (
	"context"
	"database/sql"
	d3pgx "github.com/godzie44/d3/adapter/pgx"
	"github.com/godzie44/d3/orm"
	"github.com/jackc/pgx/v4"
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
pgConn, _ := pgx.Connect(context.Background(), os.Getenv("DB"))
d3orm := orm.NewOrm(d3pgx.NewPgxDriver(pgConn))
_ = d3orm.Register(&user{})
```
3. Create session and repository.
```go
ctx := d3orm.CtxWithSession(context.Background())
userRepository, _ := d3orm.MakeRepository(&user{})
```
4. Find existing user by id.
```go
query := userRepository.MakeQuery().AndWhere("id = ?", 1)
existingUser, _ := userRepository.FindOne(ctx, query)
```
5. Update existing entity. Create new entity after.
```go
existingUser.name = "new name"

newUser := &user{name: "new user"}
userRepository.Persists(ctx, newUser)
```
6. Flush all changes to database.
```go
orm.Session(ctx).Flush()
```