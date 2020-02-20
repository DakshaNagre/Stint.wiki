# API
## User API
### /registerUser, Method = POST
**Request**
```
body{
    "email": "john.doe@stint.com",
    "password": "&t!%t483tt37!53",
    "confirmPassword": "&t!%t483tt37!53",
    "name": "John Doe",
    "phone": "+c prov-call-stint"
}
```
**Response**
```
    "user_id": "b63kwjdhbkajjsnbq23i12k3em2ndasdksahdg21edmasn",
    "email": "john.doe@stint.com",
    "password": null,
    "name": "John Doe",
    "phone": "+c prov-call-stint"
```
### /login, Method = POST
**Request**
* The 'deviceToken' represents the android device token. It is optional parameter.
```
body{
    "email": "john.doe@stint.com",
    "password": "&t!%t483tt37!53",
    "deviceToken": "hdkjhaskdhgiadhkasdkjahsjl..." 
}
```
**Response**
* The token is JWT token, which should be used to access the other API where authentication is needed.
```
    "user_id": "b63kwjdhbkajjsnbq23i12k3em2ndasdksahdg21edmasn",
    "email": "john.doe@stint.com",
    "password": null,
    "name": "John Doe",
    "phone": "+c prov-call-stint",
    "token": "jsdhalwsjdkaksjdkj;lakfjebofhpwajfnsc vdskndfkauwjdflnmsvdbao...",
    "emailNotification": true,
    "pushNotification" : true,
    "image": true
```
### /editUser, Method = POST
**Request**
```
body{
    "email": "john.doe@stint.com",
    "password": "&t!%t483tt37!53",
    "confirmPassword": "&t!%t483tt37!53",
    "name": "John Doe",
    "phone": "+c prov-call-stint",
    "emailNotification": true,
    "pushNotification" : true,
    "image": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAACDgAAAPmCAYAAAALmb2ZAAAMTWlDQ1..."
}
```
**Response**
```
    "user_id": "b63kwjdhbkajjsnbq23i12k3em2ndasdksahdg21edmasn",
    "email": "john.doe@stint.com",
    "password": null,
    "name": "John Doe",
    "phone": "+c prov-call-stint",
    "emailNotification": true,
    "pushNotification" : true,
    "image": true
```

## Boards API
### /createBoard, Method = POST
**Request**
```
headers{
    "Authorization": "jsdhalwsjdkaksjdkj;lakfjebofhpwajfnsc vdskndfkauwjdflnmsvdbao...",
    "content-type": "Application/json"
}
body{
    "name": "interviews",
    "color": "#fefefe"
}
```
**Response**
```
    "user_id": "b63kwjdhbkajjsnbq23i12k3em2ndasdksahdg21edmasn",
    "board_id": "bdhajshkdjakdahskdjbasmdjklasjdkajsbdkjashdbj",
    "description": null,
    "color": "#fefefe",
    "name": "interviews",
    "image": false
```
### /editBoard, Method = POST
**Request**
```
headers{
    "Authorization": "jsdhalwsjdkaksjdkj;lakfjebofhpwajfnsc vdskndfkauwjdflnmsvdbao...",
    "content-type": "Application/json"
}
body{
    "board_id": "bdhajshkdjakdahskdjbasmdjklasjdkajsbdkjashdbj",
    "description": "Board to keep track of tasks related to interviews",
    "color": "#fefefe",
    "name": "interviews",
    "image": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAACDgAAAPmCAYAAAALmb2ZAAAMTWlDQ1..."
}
```
**Response**
```
    "user_id": "b63kwjdhbkajjsnbq23i12k3em2ndasdksahdg21edmasn",
    "board_id": "bdhajshkdjakdahskdjbasmdjklasjdkajsbdkjashdbj",
    "description": "Board to keep track of tasks related to interviews",
    "color": "#fefefe",
    "name": "interviews",
    "image": true
```
### /getBoards, Method = GET
**Request**
```
headers{
    "Authorization": "jsdhalwsjdkaksjdkj;lakfjebofhpwajfnsc vdskndfkauwjdflnmsvdbao...",
    "content-type": "Application/json"
}
```
**Response**
```
    "user_id": "b63kwjdhbkajjsnbq23i12k3em2ndasdksahdg21edmasn",
    "board_id": "bdhajshkdjakdahskdjbasmdjklasjdkajsbdkjashdbj",
    "description": "Board to keep track of tasks related to interviews",
    "color": "#fefefe",
    "name": "interviews",
    "image": true
```

## Swimlanes API
### /createSwimLane, Method = POST
**Request**
```
headers{
    "Authorization": "jsdhalwsjdkaksjdkj;lakfjebofhpwajfnsc vdskndfkauwjdflnmsvdbao...",
    "content-type": "Application/json"
}
body{
    "title": "applied",
    "boardId": "bdhajshkdjakdahskdjbasmdjklasjdkajsbdkjashdbj",
    "position": 0
}
```
**Response**
```
    "id": "jasdhkajhdkasjdhkjasjdlhkasdjhkjasdjhkjasdhl",
    "boardId": "bdhajshkdjakdahskdjbasmdjklasjdkajsbdkjashdbj",
    "position": 0,
    "title": "interviews",
    "cards":[]
```
### /editSwimLane, Method = POST
**Request**
```
headers{
    "Authorization": "jsdhalwsjdkaksjdkj;lakfjebofhpwajfnsc vdskndfkauwjdflnmsvdbao...",
    "content-type": "Application/json"
}
body{
    "_id": "jasdhkajhdkasjdhkjasjdlhkasdjhkjasdjhkjasdhl",
    "title": "Apply to",
    "boardId": "bdhajshkdjakdahskdjbasmdjklasjdkajsbdkjashdbj",
    "position": 0
}
```
**Response**
```
    "id": "jasdhkajhdkasjdhkjasjdlhkasdjhkjasdjhkjasdhl",
    "boardId": "bdhajshkdjakdahskdjbasmdjklasjdkajsbdkjashdbj",
    "position": 0,
    "title": "Apply to"
```
### /getSwimLanes/boardId/bdhajshkdjakdahskdjbasmdjklasjdkajsbdkjashdbj, Method = GET
**Request**
```
headers{
    "Authorization": "jsdhalwsjdkaksjdkj;lakfjebofhpwajfnsc vdskndfkauwjdflnmsvdbao...",
    "content-type": "Application/json"
}
```
**Response**
```[
    { 
      "laneId": "jasdhkajhdkasjdhkjasjdlhkasdjhkjasdjhkjasdhl",
      "boardId": "bdhajshkdjakdahskdjbasmdjklasjdkajsbdkjashdbj",
      "position": 0,
      "title": "Apply to",
      "cards": []
    },
    ...
   ]
```
## Tasks API
### /createTask, Method = POST
**Request**
```
headers{
    "Authorization": "jsdhalwsjdkaksjdkj;lakfjebofhpwajfnsc vdskndfkauwjdflnmsvdbao...",
    "content-type": "Application/json"
}
body{
    "title": "applied",
    "laneId": "jasdhkajhdkasjdhkjasjdlhkasdjhkjasdjhkjasdhl",
    "description": "Amazon",
    "notificationTimeMinutes": 0,
    "position": 0
}
```
**Response**
```
    "id": "kadsjdlkjasldkjaslkdjlaskjdlkasjldjhaskdhaksjda",
    "title": "applied",
    "laneId": "jasdhkajhdkasjdhkjasjdlhkasdjhkjasdjhkjasdhl",
    "description": "Amazon",
    "notificationTimeMinutes": 0,
    "position": 0
```
### /editTask, Method = POST
**Request**
```
headers{
    "Authorization": "jsdhalwsjdkaksjdkj;lakfjebofhpwajfnsc vdskndfkauwjdflnmsvdbao...",
    "content-type": "Application/json"
}
body{
    "title": "applied",
    "laneId": "jasdhkajhdkasjdhkjasjdlhkasdjhkjasdjhkjasdhl",
    "id": "kadsjdlkjasldkjaslkdjlaskjdlkasjldjhaskdhaksjda",
    "description": "Amazon",
    "notificationTimeMinutes": 15,
    "dueDateTime": "2019-12-05 17:06:10",
    "position": 0
}
```
**Response**
```
    "title": "applied",
    "laneId": "jasdhkajhdkasjdhkjasjdlhkasdjhkjasdjhkjasdhl",
    "id": "kadsjdlkjasldkjaslkdjlaskjdlkasjldjhaskdhaksjda",
    "description": "Amazon",
    "notificationTimeMinutes": 15,
    "dueDateTime": "2019-12-05 17:06:10",
    "position": 0
```
## Calendar API
### /getCalendar/type/android, Method = GET
**Request**
```
headers{
    "Authorization": "jsdhalwsjdkaksjdkj;lakfjebofhpwajfnsc vdskndfkauwjdflnmsvdbao...",
    "content-type": "Application/json"
}
```
**Response**
```[
     {
       "taskId": "kadsjdlkjasldkjaslkdjlaskjdlkasjldjhaskdhaksjda",
       "taskBoardId": "bdhajshkdjakdahskdjbasmdjklasjdkajsbdkjashdbj" 
       "taskTitle": "Amazon",
       "taskDescription": "Amazon",
       "taskDueDate": "2019-12-05",
       "taskDueTime": "17:06:10",
       "taskElapsed": true
     },
     ....
   ]
```
### /getEventsBy/date/20191205, Method = GET
**Request**
```
headers{
    "Authorization": "jsdhalwsjdkaksjdkj;lakfjebofhpwajfnsc vdskndfkauwjdflnmsvdbao...",
    "content-type": "Application/json"
}
```
**Response**
```[
     {
       "title": "Amazon",
       "description": "Amazon",
       "dueDateTime": "2019-12-05 17:06:10"
     },
     ....
   ]
```