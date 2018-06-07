
```javascript
{
    entities: {
        tasks: {
          1: {
            id: 1,
            type: "moving and packing",
            date: "06/01/2018",
            time: "8:00am",
            location: "825 Battery, San Francisco, CA, 93127",
            description: "Need help packing",
            need_vehicle: true,
            user_id: 11,
            tasker_id: 28,
            complete: false
          },
          2: {
            id: 2,
            type: "laundry",
            date: "05/20/2018",
            time: "4:30pm",
            location: "942 Jackson St, San Francisco, CA, 93127",
            description: "I need to do laundry so someone please help me",
            need_vehicle: false,
            user_id: 11,
            tasker_id: 31,
            complete: true
          }
        },
        users: {
            //curent user
          11: {
            id: 11,
            first_name: "Timmy",
            last_name: "Smith",
            email: "john.smith@gmail.com",
            is_tasker: false,
            reviews: 0,
            completed_tasks: 0,
            rating: null,
            tasker_description: "",
            price: null
          },
          //potential tasker for upcoming task (represented in locak slice?)
          7: {
            id: 7,
            first_name: "Harry",
            last_name: "Labbit",
            email: "harrylabbit@gmail.com",
            is_tasker: true,
            reviews: 20,
            completed_tasks: 55,
            rating: "98%",
            user_description: "I will do anything.",
            price: 30,
          }
      },
    ui: {
      type: 'Mounting'
    },
    errors:{
        sessionErrors: []
    },
    session:{
        currentUser:{
            id: 11,
            first_name: "Timmy",
            last_name: "Smith",
            email: "john.smith@gmail.com",
           }
    }
}
```