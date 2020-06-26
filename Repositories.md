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
#### Fetching entities
#### Saving new entities