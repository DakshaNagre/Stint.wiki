# **API**

## **User API**
### **/registerUser, Method = POST**

**Request**
body{
    "email": "john.doe@stint.com",
    "password": "&t!%t483tt37!53",
    "confirmPassword": "&t!%t483tt37!53",
    "name": "John Doe",
    "phone": "+c prov-call-stint"
}

**Response**
"user_id": "b63kwjdhbkajjsnbq23i12k3em2ndasdksahdg21edmasn",
    "email": "john.doe@stint.com",
    "password": null,
    "name": "John Doe",
    "phone": "+c prov-call-stint"


## **/login, Method = POST**
**Request**
* The 'deviceToken' represents the android device token. It is optional parameter.
body{
    "email": "john.doe@stint.com",
    "password": "&t!%t483tt37!53",
    "deviceToken": "hdkjhaskdhgiadhkasdkjahsjl..." 
}

**Response**
* The token is JWT token, which should be used to access the other API where authentication is needed.
"user_id": "b63kwjdhbkajjsnbq23i12k3em2ndasdksahdg21edmasn",
"email": "john.doe@stint.com",
"password": null,
"name": "John Doe",
"phone": "+c prov-call-stint",
"token": "jsdhalwsjdkaksjdkj;lakfjebofhpwajfnsc vdskndfkauwjdflnmsvdbao...",
"emailNotification": true,
"pushNotification" : true,
"image": true   

## **/editUser, Method = POST**

  