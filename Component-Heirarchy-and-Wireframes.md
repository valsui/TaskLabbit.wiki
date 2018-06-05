## Functional Component Hierarchy
### Root : `/`
* `Root` 
    * `App` 
        * `NavBar`
        * `MainPage`
        * `Footer`

***
### Login : `/login`
`Login`<br/>
* `LoginContainer` + `LoginForm`

[![Login.png](https://s15.postimg.cc/j6dyqa5e3/Login.png)](https://postimg.cc/image/itmkk3n47/)

***

### Sign Up : `/signup`
`Sign Up`
* `SignUpContainer` + `SignUpForm`

[![Sign_Up.png](https://s15.postimg.cc/c363akcsb/Sign_Up.png)](https://postimg.cc/image/4affil6t3/)
***
### NavBar : `/`
`NavBar`<br/>
    * `SessionButtonsContainer` + `SessionButtons` (login/logout buttons)   
        * `State: session`<br/>
### Main : `/`
`Main Page`<br/>
* `Main Header Splash`<br/>
        * `Main Header Tasks`<br/>
            * `TaskButton` -component<br/>
        * `TaskSearchContainer` + `TaskSearchComponent`<br/>
    * `Main Body`<br/>
        * `SpecificTaskButton` -component

[![Main.png](https://s15.postimg.cc/e7qgbvjmj/Main.png)](https://postimg.cc/image/yrvaaczdj/)
***
### Task Details : `/task/new`
`Task Details Form`

[![Details.png](https://s15.postimg.cc/7jtup9sej/Details.png)](https://postimg.cc/image/vnkmdkavb/)***
### Task Price : `/task/price`
`Task Price Form`<br/>
    * `TaskerIndexContainer` + `TaskerIndexComponent` <br/>
        * `TaskerItem`<br/>
    * `TaskDateForm`<br/>

[![PIck_Tasker.png](https://s15.postimg.cc/vz22q0m2z/PIck_Tasker.png)](https://postimg.cc/image/uwrw7h39j/)
``
### Task Confirm : `/task/confirm`
`Task Confirmation Form`
   * `ConfirmationForm`<br/>
[![Confirm.png](https://s15.postimg.cc/wbtgw99ij/Confirm.png)](https://postimg.cc/image/plczmtmcn/)
***

### Dashboard
`Dashboard` : `/:userId/dashboard`
* `TaskIndexContainer` + `TaskIndex`
* `TaskSearch`
[![Dashboard.png](https://s15.postimg.cc/kmph8dy0b/Dashboard.png)](https://postimg.cc/image/z5wm9sr53/)