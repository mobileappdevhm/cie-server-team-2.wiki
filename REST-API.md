# REST API of the server
> The following points demonstrate the usage of the REST API of the CiE server.
> All objects are encoded as JSON.
> Legend:
> - Methods without access restriction are marked with: **ALL**
> - Methods only usable with normal user priviliges are marked with: **RESTRICTED**
> - Methods only usable with administrator priviliges are marked with: **ADMIN**


## Authentication
> URL: `http://example.de/api/auth`

### GET Requests
- **Initialize** (ALL): GET /api/auth - Initializes a default administrator in case the application does not have one (Only interesting for the web interface)

### POST Requests
- **Sign in** (ALL): POST /api/auth/signin - Sign a user in, pass the user object (with {email: "blabla@hm.edu", password: "password"} over and get the access token in return
- **Sign up (Register)** (ADMIN): POST /api/auth/signup - Register a user with firstName, lastName, email, password and isAdministrator flag

## Users
> URL: `http://example.de/api/users`


## Courses
> URL: `http://example.de/api/courses`


## Departments
> URL: `http://example.de/api/departments`

### GET Requests
- **Find all departments** (ALL): GET /api/departments - Returns all departments in a list
- **Find a specific department** (ALL): GET /api/departments/{ID} - Returns the department with the passed id

### POST Requests
- **Create department** (ADMIN): POST /api/departments - Pass department object and get the created department in return

### PUT Requests
- **Update department** (ADMIN): PUT /api/departments - Pass the department object and get the updated department in return

### DELETE Requests
- **Delete department** (ADMIN): DELETE /api/departments/{ID} - Pass the ID of the department to delete


## Campuses (Locations)
> URL: `http://example.de/api/locations`

### GET Requests
- **Find all campuses** (ALL): GET /api/locations - Returns all campuses in a list
- **Find a specific campus** (ALL): GET /api/locations/{ID} - Returns the campus with the passed id

### POST Requests
- **Create campus** (ADMIN): POST /api/locations - Pass campus object and get the created campus in return

### PUT Requests
- **Update campus** (ADMIN): PUT /api/locations - Pass the campus object and get the updated campus in return

### DELETE Requests
- **Delete campus** (ADMIN): DELETE /api/locations/{ID} - Pass the ID of the campus to delete


## Lecturers
> URL: `http://example.de/api/lecturers`

### GET Requests
- **Find all lecturers** (ALL): GET /api/lecturers - Returns all lecturers in a list
- **Find a specific lecturer** (ALL): GET /api/lecturers/{ID} - Returns the lecturer with the passed id

### POST Requests
- **Create lecturer** (ADMIN): POST /api/lecturers - Pass lecturer object and get the created lecturer in return

### PUT Requests
- **Update lecturer** (ADMIN): PUT /api/lecturers - Pass the lecturer object and get the updated lecturer in return

### DELETE Requests
- **Delete lecturer** (ADMIN): DELETE /api/lecturers/{ID} - Pass the ID of the lecturer to delete