# General Setup
* Clone this repository using SSH or HTTPS
* Backend is located under `$REPOSITORY_HOME/server`, refer to [[Developer-Environment-Setup#backend-setup]]
* Frontend is located under `$REPOSITORY_HOME/client`, refer to [[Developer-Environment-Setup#frontend-setup]]
* Database should already be set up publicly, refer to [[Developer-Environment-Setup#database]] to create a local mock database for testing.

# Backend Setup
## Python
We are using the latest current Python version (**3.14.3**). 

1. **Verify Python Version:** Ensure you have Python 3.14.3 installed. You can find the downloads on the offical [Python](https://www.python.org/downloads/) site.
   ```bash
   python --version
   ```
2. **Create a Virtual Environment:** We use virtual environments to isolate our dependencies.
   ```bash
   python -m venv .venv
   ```
3. **Activate the Environment:**
   * *Mac/Linux:* `source venv/bin/activate`
   * *Windows:* `venv\Scripts\activate.bat`
4. **Install Dependencies:**
   ```bash
   pip install flask flask-cors pymongo
   ```
## Database

Contains three collections: User, Project, HardwareSet

```
Structure of User entry (unique key: userID):

User = {
    'username': username,
    'userId': userId,
    'password': password,
    'projects': [project1_ID, project2_ID, ...]
    'hwList': [hw1_ID, hw2_ID, ...]
}
```
```
Structure of Project entry (unique key: projectID):

Project = {
    'projectName': projectName,
    'projectId': projectId,
    'description': description,
    'hwSets': {HW1: 0, HW2: 10, ...},
    'users': [user1, user2, ...]
}
```
```
Structure of Hardware Set entry (uinque key: hwName:
HardwareSet = {
    'hwName': hwSetName,
    'capacity': initCapacity,
    'availability': initCapacity
}
```

# Frontend Setup
We use NPM for JavaScript package management and Vite for our build tool.

1. **Install Dependencies:**
   ```bash
   npm install
   ```
2. **Run the Development Server:**
   ```bash
   npm start
   ```