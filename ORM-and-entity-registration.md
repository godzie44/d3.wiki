Top level object in d3 infrastructure is orm.Orm instance. Orm control lower level objects (like sessions or repositories). Before d3 orm manage some type of entity it require for register this type. Here is example of create Orm instance and register User entitiy:
```go
d3orm := orm.NewOrm(&someDriver)
if err = d3orm.Register((*User)(nil)); err != nil {
    log.Fatal(err)
}
```

Note, before register entity you need generate code for this entity by d3 tool.
