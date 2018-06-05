## Functional Component Hierarchy
### Root : `/`
    * `App` 
        * `NavBar`
        * `MainPage`
        * `Footer`

***
### Login : `/login`
* `LoginContainer` + `LoginForm`

[![Login.png](https://s15.postimg.cc/j6dyqa5e3/Login.png)](https://postimg.cc/image/itmkk3n47/)

***

### Sign Up : `/signup`
* `SignUpContainer` + `SignUpForm`

[![Sign_Up.png](https://s15.postimg.cc/c363akcsb/Sign_Up.png)](https://postimg.cc/image/4affil6t3/)
***
### NavBar : `/`
* `SessionButtonsContainer` + `SessionButtons` (login/logout buttons)   
    * `State: session`
### MainPage : `/`
* `Main Header Splash`
    * `Main Header Tasks`
        * `TaskButtonComponent`
        * `TaskSearchContainer` + `TaskSearchComponent`
    * `Main Body`
        * `SpecificTaskButtonComponent`

[![Main.png](https://s15.postimg.cc/e7qgbvjmj/Main.png)](https://postimg.cc/image/yrvaaczdj/)
***
### Task Details : `/task/new`
* `TaskDetailsFormContainer` + `TaskDeatilsFormComponent`
   * State: `tasks`, `users`

[![Details.png](https://s15.postimg.cc/7jtup9sej/Details.png)](https://postimg.cc/image/vnkmdkavb/)***
### Task Price : `/task/price`
* `TaskerIndexContainer` + `TaskerIndexComponent` 
   * `TaskerIndexItem`
      * State: `users`
      * Props: `users for task type` - array of users that perform task type
* `TaskDateFormContainer` + `TaskDateFormComponent`

[![PIck_Tasker.png](https://s15.postimg.cc/vz22q0m2z/PIck_Tasker.png)](https://postimg.cc/image/uwrw7h39j/)
``
### Task Confirm : `/task/confirm`
* `ConfirmationFormContainer` + `ConfirmationFormComponent`
   * state: `task`, `users`
[![Confirm.png](https://s15.postimg.cc/wbtgw99ij/Confirm.png)](https://postimg.cc/image/plczmtmcn/)
***

### Dashboard : `/:userId/dashboard`
* `TaskIndexContainer` + `TaskIndexComponent`
   *`TaskIndexItem`
      * State: `users`, `tasks`
   * Component: 
      * `TaskIndexItem`
      * State: `task[:id]`, `users[:id]`
* `TaskSearchContainer` + `TaskSearchComponent`
   * Props: `TaskTypes`
[![Dashboard.png](https://s15.postimg.cc/kmph8dy0b/Dashboard.png)](https://postimg.cc/image/z5wm9sr53/)