## Functional Component Hierarchy
### Root
* `Root`
    * `App`
        * `NavBar`
        * `MainPage`
        * `Footer`
### NavBar
`NavBar`
    * `SessionButtonsContainer` + `SessionButtons` (login/logout buttons)          
        * `State: session`

### Login 
`Login`
* `LoginContainer` + `LoginForm`

### Sign Up
`Sign Up`
* `SignUpContainer` + `SignUpForm`

### Main
`Main Page`
    * `Main Header Splash`
        * `Main Header Tasks`
            * `TaskButton` -component
        * `TaskSearchContainer` + `TaskSearchComponent`
    * `Main Body`
        * `SpecificTaskButton` -component

### Task Details
`Task Details Form`
will have task keyword as prop
    * `Task Interest Form`
    * `Task Location Form`
    * `Task Details Time Form`
    * `Task Details Form`
         
### Task Price
`Task Price Form`
    * `TaskerIndexContainer` + `TaskerIndexComponent` 
        * `TaskerItem`
    * `TaskPriceContainer`
        * `TaskTime`
        * `TaskDate`
        * `TaskerSort`

### Task Confirm
`Task Confirmation Form`
   * `ConfirmationForm`



--- --- --- 
[![Session.png](https://s15.postimg.cc/lhwlr1hwr/Session.png)](https://postimg.cc/image/hyao18f6v/)
[![Main_Page.png](https://s15.postimg.cc/7bc9iizsr/Main_Page.png)](https://postimg.cc/image/9so0psjp3/)
### Describe Task
* 
[![Describe_Task.png](https://s15.postimg.cc/55mk1ebbv/Describe_Task.png)](https://postimg.cc/image/n8fmsm76f/)
### Booking and Pricing
[![Select_Price.png](https://s15.postimg.cc/8p8hrfbjf/Select_Price.png)](https://postimg.cc/image/xii1s2ujr/)
### Confirmation
[![Confirmation.png](https://s15.postimg.cc/43cdj4v63/Confirmation.png)](https://postimg.cc/image/r4syovutj/)
### Dashboard
[![Dashboard.png](https://s15.postimg.cc/55mk1sgl7/Dashboard.png)](https://postimg.cc/image/b6k8yv37b/)
