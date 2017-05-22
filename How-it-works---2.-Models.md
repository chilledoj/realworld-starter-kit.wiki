If we have to define a function which acts upon the database, there are different ways in which we can access the DB pool variable from within the function.
+ Global variable,
   ```go
   var db *sql.DB
   func GetSomethingFromDB(args ...interface{}) error{
     db.Query....
   }
   ```
   As we are structuring our code across sub packages, we cannot share the global variable as that may end up creating a circular dependency.
+ Dependency Injection,
   ```go
   func GetSomethingFromDB(db *sql.DB, args ...interface{}) error{
     db.Query....
   }
   ```
+ Custom db type wrapper
   ```go
   type MyDB struct{
     *sql.DB
   }
   func(db *MyDB) GetSomethingFromDB(args ...interface{}) error{
     db.Query...
   }
   ```
This codebase has chosen to go with using a custom db type wrapper as found in the ``db.go`` file.
```go
type AppDB struct {
	DB *sql.DB
}
```
N.B. Although we could have just embedded the ``*sql.DB`` within the custom type, rather than making it an attribute, this would mean that the object would also inherit all of the methods of sql.DB.
```go
type AppDB struct {
	*sql.DB
}
```
This then means that we can write functions as methods of this type in order to access the DB.
e.g. To create a function to find the user by email address
```go
// UserByEmail does exactly what it does on the tin
func (adb *AppDB) UserByEmail(email string) (*User, error) {
	var u User
	if err := adb.DB.QueryRow(qUserByEmail, email).Scan(&u.ID, &u.Username, &u.Email, &u.password, &u.Bio, &u.Image); err != nil {
		return &u, err
	}
	return &u, nil
}
```
All model objects are defined as types within the models directory and struct tags have been added to aid in defining the name of the attribute in the DB and when encoding/decoding JSON.
e.g.
```go
// User model
type User struct {
	ID       uint   `db:"id" json:"id"` // using uint for Mysql autoincrement (also could be serial for postgres)
	Username string `db:"username" json:"username"`
	password string `db:"password"` // not exported so don't have to specify json:"-"
	Token    string `db:"-" json:"token"`
	Email    string `db:"email" json:"email"`
	Bio      string `db:"bio" json:"bio"`   // this property is expected in json so no need to be sql.NullString
	Image    string `db:"img" json:"image"` // this property is expected in json so no need to be sql.NullString
}
```
The api schema defined by the real world starter kit shows all attributes of each object, and does not provide any information as to whether they can be optional or not in the response JSON. As such all attributes have been defined as strict types and there is no need for the use of ``SQL.Null<type>``.

For all JSON responses there is always a root JSON attribute that holds the model data, singular or array. A few wrapper structs are defined to meet this need.

e.g. User (singular)
```go
type UserResponse struct {
	User *User `json:"user"`
}
```
e.g. Articles (singluar + multiple)
```go
type SingleArtJSONResponse struct {
	Article *Article `json:"article"`
}
type MultipleArtJSONResponse struct {
	Articles      []*Article `json:"articles"`
	ArticlesCount int        `json:"articlesCount"`
}
```
With this setup, all that is needed to respond with JSON in our HTTP handlers is to marshal the object to the writer.
e.g.
```go
u := &User{ID: 1, Username: "testing", Email: "test@test.com", password: "password", Token: "jwthere"}
json.NewEncoder(w).Encode(UserResponse{u})
// outputs: 
// {"user":{"id":1,"username":"testing","token":"jwthere","email":"test@test.com","bio":"","image":""}}
```