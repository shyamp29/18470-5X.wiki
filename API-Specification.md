Here is an example format:
#### Creating a new user
<details>
 <summary><code>POST</code> <code><b>/user</b></code> <code>(Creates new user in database)</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | name | required | String | Name of new user |
> | age | optional | int | Age of user |



##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201` | `text/plain;charset=UTF-8` | `User created successfully` |
> | `400` | `application/json` | `{"code":"400","message":"Bad Request"}` |

</details>

#### 1. Creating a new user

<details>
 <summary><code>POST</code> <code><b>/add_user</b></code> <code>(Creates new user in database)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  username  | string  | user name  | 
>|  userId    |  string | user ID    |
>|  password  |  string | password  |

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 201  | text  | User added successfully, Please login  |
>|  400 | text  | UserID already exist  | 

</details>
