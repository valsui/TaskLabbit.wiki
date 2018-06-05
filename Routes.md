## HTML
* `GET/` `StaticPagesController#root`
## Front End Routes

* `/login` - login user
* `/signup` - sign up user
* `:userId/dashboard` - user homepage
* `/task/new` - start new task 
* `/main` - splash page
* `/task/price` - pick tasker
* `/task/confirm` - task confirmation page
***
## Back End Routes

### users
* `'GET' /api/users` - users index
* `'GET' /api/users/:id` - user info
* `'POST /api/users` - create new user (sign up)
### tasks
* `'GET' /api/tasks` - tasks index
* `'GET' /api/tasks/:id` - tasks info
* `'POST' /api/tasks` - create task
* `'PATCH' /api/tasks/:id` - task update
* `'DELETE' /api/tasks/:id` - task delete
### session
* `'POST' /api/session` - login
* `'DELETE' /api/session` - logout