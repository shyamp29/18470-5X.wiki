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

## Users API

<details>
 <summary><code>POST</code> <code><b>/api/users/register</b></code> <code>(Creates a new user in the database)</code></summary>

>| name     | data type | description       |
>|----------|-----------|-------------------|
>| username | string    | user name         | 
>| userId   | string    | user ID           |
>| password | string    | password          |

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | username registered successfully...                    | `{"message": "..."}`                 |
>| 400       | application/json | Invalid JSON data                                      | `{"message": "..."}`                |
>| 401       | application/json | Missing required fields                                | `{"message": "..."}`                |
>| 409       | application/json | userId already exists                                  | `{"message": "..."}`                |

</details>


<details>
 <summary><code>POST</code> <code><b>/api/users/login</b></code> <code>(Logs in a user and creates a session)</code></summary>

>| name     | data type | description       |
>|----------|-----------|-------------------|
>| userId   | string    | user ID           |
>| password | string    | password          |

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | username logged in successfully                        | `{"message": "...", `**`"userId"`**`: "...", `**`"username"`**`: "..."}` |
>| 400       | application/json | Invalid JSON data                                      | `{"message": "..."}`                |
>| 401       | application/json | Missing required fields                                | `{"message": "..."}`                |
>| 409       | application/json | userId does not exist / Incorrect password             | `{"message": "..."}`                |

</details>

<details>
 <summary><code>POST</code> <code><b>/api/users/logout</b></code> <code>(Clears local session)</code></summary>

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | Logged out successfully                                | `{"message": "..."}`                 |

</details>


<details>
 <summary><code>POST</code> <code><b>/api/users/reset-password</b></code> <code>(Resets user password using session userId)</code></summary>

>| name        | data type | description       |
>|-------------|-----------|-------------------|
>| oldPassword | string    | Current password  |
>| newPassword | string    | New password      |

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | password reset successful                              | `{"message": "..."}`                 |
>| 400       | application/json | Invalid JSON data                                      | `{"message": "..."}`                |
>| 401       | application/json | Missing required fields                                | `{"message": "..."}`                |
>| 409       | application/json | Incorrect password                                     | `{"message": "..."}`                |

</details>


---

## Projects API

<details>
 <summary><code>GET</code> <code><b>/api/projects/</b></code> <code>(Fetches the authenticated user's project list)</code></summary>

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | Projects fetched successfully                          | `{"message": "...", `**`"projectsList"`**`: [...]}` |
>| 404       | application/json | No projects found                                      | `{"message": "..."}`                |

</details>


<details>
 <summary><code>POST</code> <code><b>/api/projects/create</b></code> <code>(Creates a new project)</code></summary>

>| name        | data type | description       |
>|-------------|-----------|-------------------|
>| name        | string    | Project Name      |
>| projectId   | string    | Unique Project ID |
>| description | string    | Description       |

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | Project added successfully                             | `{"message": "...", `**`"projectId"`**`: "...", `**`"name"`**`: "..."}` |
>| 400       | application/json | Invalid JSON data                                      | `{"message": "..."}`                |
>| 401       | application/json | Missing required fields                                | `{"message": "..."}`                |
>| 409       | application/json | ProjectID already exists                               | `{"message": "..."}`                |

</details>


<details>
 <summary><code>GET</code> <code><b>/api/projects/&lt;projectId&gt;</b></code> <code>(Gets full project information)</code></summary>

>| name      | location | description       |
>|-----------|----------|-------------------|
>| projectId | URL path | The unique ID     |

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | Project found                                          | `{"message": "...", `**`"project"`**`: {...}}` |
>| 400       | application/json | Invalid JSON data                                      | `{"message": "..."}`                |
>| 401       | application/json | Missing required fields                                | `{"message": "..."}`                |
>| 404       | application/json | ProjectID not found                                    | `{"message": "..."}`                |

</details>


<details>
 <summary><code>POST</code> <code><b>/api/projects/add_user_to_project</b></code> <code>(Adds a user to a specific project)</code></summary>

>| name      | data type | description       |
>|-----------|-----------|-------------------|
>| projectId | string    | Project ID        |
>| userId    | string    | User ID to add    |

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | User added successfully                                | `{"message": "..."}`                 |
>| 400       | application/json | Invalid JSON data                                      | `{"message": "..."}`                |
>| 401       | application/json | Missing required fields                                | `{"message": "..."}`                |
>| 404       | application/json | User is not the owner / Project not found              | `{"message": "..."}`                |

</details>

<details>
 <summary><code>POST</code> <code><b>/api/projects/checkout</b></code> <code>(Returns project hardware to global pool)</code></summary>

>| name      | data type | description       |
>|-----------|-----------|-------------------|
>| setName   | string    | Hardware set name |
>| qty       | integer   | Qty to checkout   |

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | Hardware checked out successfully                      | `{"message": "...", `**`"CheckedOut"`**`: 10, `**`"Availability"`**`: 20, `**`"error"`**`: 0}` |
>| 206       | application/json | Requested qty exceeds allocation...                    | `{"message": "...", `**`"CheckedOut"`**`: 5, `**`"Availability"`**`: 20, `**`"error"`**`: -1}` |
>| 400       | application/json | Invalid JSON data                                      | `{"message": "..."}`                |
>| 401       | application/json | Missing required fields                                | `{"message": "..."}`                |
>| 404       | application/json | Hardware not found                                     | `{"message": "...", `**`"error"`**`: -1}` |

</details>

<details>
 <summary><code>POST</code> <code><b>/api/projects/checkin</b></code> <code>(Requests/Borrows global hardware for project)</code></summary>

>| name      | data type | description       |
>|-----------|-----------|-------------------|
>| setName   | string    | Hardware set name |
>| qty       | integer   | Qty to checkin    |

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | Hardware space requested successfully                  | `{"message": "...", `**`"CheckedIn"`**`: 10, `**`"Availability"`**`: 20, `**`"error"`**`: 0}` |
>| 400       | application/json | Invalid JSON data                                      | `{"message": "..."}`                |
>| 401       | application/json | Missing required fields                                | `{"message": "..."}`                |
>| 404       | application/json | Requested hardware space not available...              | `{"message": "...", `**`"error"`**`: -1}` |

</details>

---

## Hardware API

<details>
 <summary><code>POST</code> <code><b>/api/hardware/create</b></code> <code>(Initializes a new global hardware capacity)</code></summary>

>| name     | data type | description       |
>|----------|-----------|-------------------|
>| setName  | string    | Name of new HW    |
>| capacity | integer   | Initial capacity  |

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 201       | application/json | Hardware set created successfully                      | `{"message": "..."}`                 |
>| 400       | application/json | Hardware set name already exists                       | `{"message": "..."}`                |

</details>


<details>
 <summary><code>POST</code> <code><b>/api/hardware/add_capacity</b></code> <code>(Adds more capacity to an existing hardware set)</code></summary>

>| name        | data type | description            |
>|-------------|-----------|------------------------|
>| setName     | string    | Name of the HW set     |
>| addCapacity | integer   | Capacity to add higher |

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | Hardware set capacity updated successfully             | `{"message": "..."}`                 |
>| 400       | application/json | Hardware set not found / Capacity must be positive     | `{"message": "..."}`                |

</details>


<details>
 <summary><code>GET</code> <code><b>/api/hardware/&lt;setName&gt;</b></code> <code>(Fetches info for one hardware set)</code></summary>

>| name    | location | description       |
>|---------|----------|-------------------|
>| setName | URL path | The name to query |

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | Hardware set found                                     | `{"message": "...", `**`"hardwareSet"`**`: {...}}` |
>| 400       | application/json | Invalid JSON data                                      | `{"message": "..."}`                |
>| 401       | application/json | Missing required fields                                | `{"message": "..."}`                |
>| 404       | application/json | Hardware set not found                                 | `{"message": "..."}`                |

</details>


<details>
 <summary><code>GET</code> <code><b>/api/hardware</b></code> <code>(Fetches all hardware sets on the server)</code></summary>

#Outputs:
>| http code | content type     | response (message)                                     | json response format                                  |
>|-----------|------------------|--------------------------------------------------------|-------------------------------------------------------|
>| 200       | application/json | ... hardware sets found                                | `{"message": "...", `**`"hardwareSets"`**`: [...]}` |
>| 400       | application/json | Invalid JSON data                                      | `{"message": "..."}`                |
>| 404       | application/json | No hardware sets found                                 | `{"message": "..."}`                |

</details>
