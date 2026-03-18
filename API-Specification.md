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

# API Specification

This document outlines all the API endpoints defined in `app.py` and references their interaction with `usersDB.py`, `projectsDB.py`, and `hardwareDB.py`.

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
>| 400  | text  | UserID already exists / Missing required fields / Invalid JSON data | 

</details>

#### 2. User Login

<details>
 <summary><code>POST</code> <code><b>/login</b></code> <code>(Authenticates a user and starts a session)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  userId    |  string | user ID    |
>|  password  |  string | password  |

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 200  | text  | Login successful  |
>| 400  | text  | Missing required fields / Invalid JSON data | 
>| 401  | text  | User ID does not exist / Incorrect password | 

</details>

#### 3. Reset Password

<details>
 <summary><code>POST</code> <code><b>/reset_password</b></code> <code>(Resets the user's password using current password)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  oldPassword  |  string | user's current password    |
>|  newPassword  |  string | new password to be set  |

*(Note: `userId` is obtained from the Flask session)*

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 200  | text  | Password reset successful  |
>| 400  | text  | Missing required fields / Invalid JSON data | 
>| 401  | text  | User not found / UserId and username do not match | 

</details>

#### 4. Forgot Password

<details>
 <summary><code>POST</code> <code><b>/forgot_password</b></code> <code>(Resets password without having the old password via username verification)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  userId    |  string | user ID    |
>|  username  |  string | user name  |
>|  newPassword|  string | new password to be set  |

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 200  | text  | Password reset successful  |
>| 400  | text  | Missing required fields / Invalid JSON data | 
>| 401  | text  | User not found / Error matching credentials | 

</details>

#### 5. Get User Projects List

<details>
 <summary><code>POST</code> <code><b>/get_user_projects_list</b></code> <code>(Fetches the list of user projects)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  (any)     | JSON object| Requires a valid JSON payload like `{}` to trigger |

*(Note: `userId` is obtained from the Flask session)*

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 200  | application/json | `{"success": true, "message": ["project1_ID", "project2_ID", ...]}` (List of project IDs strings as the message payload)  |
>| 400  | text  | User not found / Invalid JSON data | 

</details>

#### 6. Get User Hardware List

<details>
 <summary><code>POST</code> <code><b>/get_user_hw_names</b></code> <code>(Fetches all hardware names associated with the user)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  (any)     | JSON object| Requires a valid JSON payload like `{}` to trigger |

*(Note: `userId` is obtained from the Flask session)*

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 201  | application/json | `{"success": true, "message": ["hw1", "hw2", ...]}` (List of hardware names as the message payload)  |
>| 400  | text  | Missing required fields / Invalid JSON data / User not found | 

</details>

#### 7. Main Page

<details>
 <summary><code>GET</code> <code><b>/main</b></code> <code>(Main page data - Work in progress)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  -         | -         | No parameters required | 

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 200  | application/json | `{}` (Empty JSON object currently)  |

</details>

#### 8. Create a New Project

<details>
 <summary><code>POST</code> <code><b>/create_project</b></code> <code>(Creates a new project in the database)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  projectName| string  | project name  | 
>|  projectId  | string  | project ID    |
>|  description| string  | description of the project |

*(Note: `userId` is obtained from the Flask session)*

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 201  | text  | Project added successfully  |
>| 400  | text  | ProjectID already exists / Missing required fields / Invalid JSON data | 

</details>

#### 9. Get Project Information

<details>
 <summary><code>POST</code> <code><b>/get_project_info</b></code> <code>(Fetches specific detailed information about a project)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  projectId  | string  | project ID    |

*(Note: `userId` is obtained from the Flask session, and `projectId` is saved into the session)*

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 200  | application/json | `{"success": true, "message": { "projectName": "name", "projectId": "123", "description": "desc", "hwSets": {"HW1": 0, "HW2": 10}, "users": ["userId1", ...] }}` (A dictionary containing project details, a dictionary mapping hardware sets to usage, and a list array of users)  |
>| 400  | text  | Project not found / Missing required fields / Invalid JSON data | 

</details>

#### 10. Add User to Project

<details>
 <summary><code>POST</code> <code><b>/add_user_to_project</b></code> <code>(Adds a specified user to a project)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  projectId  | string  | project ID    |
>|  userId     | string  | user ID    |

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 201  | text  | User added successfully  |
>| 400  | text  | User already in project / Project not found / Missing fields / Invalid JSON | 

</details>

#### 11. Check Out Hardware

<details>
 <summary><code>POST</code> <code><b>/check_out</b></code> <code>(Checks out a specified quantity of a hardware set for a project)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  hwSetName  | string  | name of the hardware set    |
>|  qty        | integer | quantity to check out |

*(Note: `projectId` and `userId` are obtained from the Flask session)*

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 201  | text  | Hardware space requested successfully  |
>| 400  | text  | Requested space not available / Missing fields / Invalid JSON data | 

</details>

#### 12. Check In Hardware

<details>
 <summary><code>POST</code> <code><b>/check_in</b></code> <code>(Checks in a specified quantity of a hardware set for a project)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  hwSetName  | string  | name of the hardware set    |
>|  qty        | integer | quantity to check in |

*(Note: `projectId` and `userId` are obtained from the Flask session)*

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 201  | text  | Hardware space returned successfully  |
>| 400  | text  | Hardware set not found / Missing fields / Invalid JSON data | 

</details>

#### 13. Create Hardware Set

<details>
 <summary><code>POST</code> <code><b>/create_hardware_set</b></code> <code>(Creates a new hardware set)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  hwName     | string  | name of the hardware set    |
>|  qty        | integer | initial capacity of hardware set |

*(Note: `userId` is obtained from the Flask session)*

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 201  | text  | Hardware set created successfully  |
>| 400  | text  | Hardware set name already exists / Missing fields / Invalid JSON data | 

</details>

#### 14. Get Hardware Info

<details>
 <summary><code>POST</code> <code><b>/get_hw_info</b></code> <code>(Fetches specific detailed information about a hardware set)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  hwName     | string  | name of the hardware set    |

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 201  | application/json | `{"success": true, "message": { "_id": "ObjectID", "hwName": "name", "capacity": 100, "availability": 100 }}` (A dictionary containing the hardware set properties such as capacity and availability integers) |
>| 400  | text  | Hardware set not found / Missing required fields / Invalid JSON data | 

</details>

#### 15. Get All Hardware Names

<details>
 <summary><code>POST</code> <code><b>/get_all_hw_names</b></code> <code>(Fetches names of all existing hardware sets)</code></summary>

>|name        | data type | description                                               |
>|-----------|------------|----------------------------------------------------------|
>|  (any)     | JSON object| Requires a valid JSON payload like `{}` to trigger |

#Outputs:
>| http code  | content-type  | response  |
>|-----------|----------------|------------------------------------------------------|
>| 201  | application/json | `{"success": true, "message": ["hwSet1", "hwSet2", ...]}` (A list array of all hardware set name strings) |
>| 400  | text  | Invalid JSON data | 


