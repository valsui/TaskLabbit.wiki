## Front End Routes
* `/login`
* `/signup`
* `/dashboard` - renders user dashboard that contains task index
* `/task/new`
* `/main`
* `/task/price`
* `/task/confirm`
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