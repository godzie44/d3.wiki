Repository provide abstraction on specific database. Besides that, this abstraction must be desinged like any other containers that using in programming language, to provide persistance ignorance principle. Let's look at example with default GO container - slice:

```go
// create user
user := &User{age: 27}
// create container for users - slice
userSlice := make([]*User)
// put user into container
userSlice = append(userSlice, user)
// get user from container
user = userSlice[0]
// update user
user.age = 28
```

D3 provide same interface, but for database:
```go
// create user
user := &User{age: 27}
// create container for users repository
userRepository, err := d3orm.MakeRepository((*User)(nil))
// put user into container
userRepository.Persists(ctx, user)
// get user from container
user, err = userRepository.FindOne(userRepository.MakeQuery().AndWhere("id = ?", 1))
// update user
user.age = 28
// and finnally: synchronize changes with database
orm.Session(ctx).Flush()
```

#### Creating repository

For create repository for entity type use Orm.MakeRepository method:

```go
userRepository, err := d3orm.MakeRepository((*User)(nil))
if err != nil {
   return err
}
```

#### Fetching entities

For fetch entities from database use repository.FindOne or FindAll methods. FindOne return first entity from result, FindAll return *Collection of entities. For define selection use instance of query.Query, you can create it by repository.MakeQuery method.

```go
query := userRepository.MakeQuery().AndWhere("age > ?", 18)

adultUser, err := userRepository.FindOne(ctx, query)
if err.Is(orm.ErrEntityNotFound) {
    fmt.Println("adult user not found")
}

adultUsers, err = userRepository.FindAll(ctx, query)
fmt.Printf("found %d users", adultUsers.Count())
```

#### Saving new entities and deleting
If you create new entity and whant save it the database use repository.Persists method. For delete existing entity - use repository.Delete method. Note that all changes will aply after session.Flush is calling.

```go
user := &User{age: 27}
userRepository.Persists(ctx, user)

// flush generate insert query
orm.Session(ctx).Flush()

userRepository.Delete(ctx, user)

// flush generate delete query
orm.Session(ctx).Flush()

user2 := &User{age: 28}
userRepository.Persists(ctx, user2)
userRepository.Delete(ctx, user2)

// no new query generated
orm.Session(ctx).Flush()
```