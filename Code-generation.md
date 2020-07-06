D3 use code generation for extract entity metadata and get access 
to entity fields. D3 require this code for every registered entity and
will return error if don't find it.
For generate code run d3 tool with parameter - a file or directory where entities exist.
All entities must be comment with "//d3:entity". Example:
```bash
d3 ./myPkg/entity.go
```