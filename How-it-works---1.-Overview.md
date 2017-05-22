# GO/Gorilla Realworld Example

The following sections detail how the go+gorilla code has been built.

## Folder Structure
+ ``main.go`` the main/entrance file for the webserver
+ ``router.go`` builds the routing for API
+ ``handlerfn/`` holds all of the handler functions for the API
+ ``models/`` holds all of the models used to interact with the databse (DB)

### main.go
The ``init`` function sets up the parsing of command line flags.


The ``main`` function is the entrance point of the application and does the following
+ Sets up a logger
   ```go
   logger := log.New(os.Stdout, "[app] ", log.LstdFlags)
   ```
+ Sets up the connection to the DB and ensures that it is conencted
   ```go
   db, err := sql.Open("mysql", dbURL)
   if err != nil {
     logger.Fatal(err)
   }
   defer db.Close()
   err = db.Ping()
   if err != nil {
     logger.Fatal(err)
   }
  ```
+ Creates a custom DB object and builds the http router (using gorilla mux). The router is passed back just by ensuring that it meets the ``http.Handler`` interface.
   ```go
   appdb := &models.AppDB{DB: db}
   	r := buildRouter(appdb, logger)
    ```
+ Starts the HTTP listener.
   ```go
   addr := fmt.Sprintf("%s:%d", host, port)
   log.Fatal(http.ListenAndServe(addr, r))
  ```

### router.go
This is where all of the routes are defined using the gorilla mux router. A sub router is defined in order to ensure the URL path is always prefixed with ``/api/``, but this could have been achieved on the main router variable ``r``. The purpose of creating a subrouter here is so that additional routes can be defined on the root path `/` as shown by the status root.
```go
r := mux.NewRouter()

r.HandleFunc("/status", func(w http.ResponseWriter, r *http.Request) {
  w.WriteHeader(http.StatusOK)
})

api := r.PathPrefix("/api").Subrouter()
```
