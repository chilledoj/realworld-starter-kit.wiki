## Background
There are 2 ways in which a function can be defined for handing a http request, and the gorilla mux library can use either of them.
+ ``http.Handler`` interface
   ```go
   type myhandler struct{}
   func(myhandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
     w.Write([]byte("
   }

   router.Handle("/",myhandler{})
   ```
+ ``http.HandleFunc`` function
   ```go
   func myhandler(w http.ResponseWriter, r *http.Request){}

   router.HandleFunc("/",myhandler)
   ```

In each of the functions that handles the http request, we usually need to get access to some global information - like DB access/functions, logger or some configuration. Just as described with the models package we could use global variables, dependency injection and custom types.
```go
// global variable
var db *sql.DB
func handler1(w http.ResponseWriter, r *http.Request){
  res, err := db.QueryRow...
}
router.HandleFunc("/",handler1)

// dependency injection
func handler1(db *sql.DB) func(http.ResponseWriter, *http.Request){
  return func(w http.ResponseWriter, r *http.Request){
    res, err := db.QueryRow...
  }
}
router.HandleFunc("/",handler1(db))

// custom type
type Handler1 struct{
  db *sql.DB
}
func (h Handler1) ServeHTTP(w http.ResponseWriter, r *http.Request){
  res, err := h.db.QueryRow...
}
router.Handler("/",Handler1{db}
```
## AppEnvironment + AppHandler
The file ``appHandler.go`` uses a combination of dependency injection and the custom type approach but augments its use by allowing a function attribute to be assigned which can be accessed by the ServeHTTP method. It also defines a custom type which holds all of the items that the handlers would need access to - custome DB type and logger.
```go
// AppEnvironment holds the database connection pool and logger
type AppEnvironment struct {
	DB     *models.AppDB
	Logger *log.Logger
}
// AppHandler is a struct to manage error providing handlers
type AppHandler struct {
	env *AppEnvironment
	fn  func(e *AppEnvironment, w http.ResponseWriter, r *http.Request) error
}
func (ah AppHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	...
}
```
The function that is included in the `AppHandler` requires the `AppEnvironment` to be injected and it returns an *error*. This allows us inject the DB and logger into the function (to ease testing), and to return errors back up to a standard error handler - which will be defined in the ServeHTTP method.
```go
func (ah AppHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	...
	if e := ah.fn(ah.env, w, r); e != nil {
		// handle e which is an error
	}
}
```

## Methodology for handlerfn package
Each route that is required will be exposed as a function that takes in an ``AppEnvironment`` variable and returns an ``http.Handler``. The ``http.Handler`` will be an ``AppHandler`` object with the relevant route handler function defined.

```go
// GetTags handler
func GetTags(ae *AppEnvironment) http.Handler {
	return AppHandler{ae, getTags}
}

func getTags(ae *AppEnvironment, w http.ResponseWriter, r *http.Request) error {
	tags, err := ae.DB.GetAllTags()
	if err != nil {
		return errors.Wrap(err, "getTags:: DB.GetTags()")
	}
	// Response
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	json.NewEncoder(w).Encode(models.TagJSONResponse{Tags: tags})
	return nil
}
```