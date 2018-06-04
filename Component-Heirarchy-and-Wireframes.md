## Functional Component Hierarchy
### Root
* `Root`
    * `App` <br/>
        * `NavBar`
        * `MainPage`
        * `Footer`

***
### Login 
`Login`<br/>
* `LoginContainer` + `LoginForm`

[![Login.png](https://s15.postimg.cc/j6dyqa5e3/Login.png)](https://postimg.cc/image/itmkk3n47/)

***

### Sign Up
`Sign Up`
* `SignUpContainer` + `SignUpForm`<br/>

[![Sign_Up.png](https://s15.postimg.cc/c363akcsb/Sign_Up.png)](https://postimg.cc/image/4affil6t3/)
***
### NavBar
`NavBar`<br/>
    * `SessionButtonsContainer` + `SessionButtons` (login/logout buttons)   
        * `State: session`<br/>
### Main
`Main Page`<br/>
* `Main Header Splash`<br/>
        * `Main Header Tasks`<br/>
            * `TaskButton` -component<br/>
        * `TaskSearchContainer` + `TaskSearchComponent`<br/>
    * `Main Body`<br/>
        * `SpecificTaskButton` -component

[![Main.png](https://s15.postimg.cc/e7qgbvjmj/Main.png)](https://postimg.cc/image/yrvaaczdj/)
***
### Task Details
`Task Details Form`<br/>
    * `Task Interest Form`<br/>
    * `Task Location Form`<br/>
    * `Task Details Time Form`<br/>
    * `Task Details Form`<br/>

[![Details.png](https://s15.postimg.cc/7jtup9sej/Details.png)](https://postimg.cc/image/vnkmdkavb/)***
### Task Price
`Task Price Form`<br/>
    * `TaskerIndexContainer` + `TaskerIndexComponent` <br/>
        * `TaskerItem`<br/>
    * `TaskPriceContainer`<br/>
        * `TaskTime`<br/>
        * `TaskDate`<br/>
        * `TaskerSort`<br/>

[![PIck_Tasker.png](https://s15.postimg.cc/vz22q0m2z/PIck_Tasker.png)](https://postimg.cc/image/uwrw7h39j/)
``
### Task Confirm
`Task Confirmation Form`
   * `ConfirmationForm`<br/>
[![Confirm.png](https://s15.postimg.cc/wbtgw99ij/Confirm.png)](https://postimg.cc/image/plczmtmcn/)
***

### Dashboard
`Dashboard`
* `TaskIndexContainer` + `TaskIndex`<br/>
* `TaskSearch`
[![Dashboard.png](https://s15.postimg.cc/kmph8dy0b/Dashboard.png)](https://postimg.cc/image/z5wm9sr53/)