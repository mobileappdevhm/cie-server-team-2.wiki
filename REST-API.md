# REST API of the server
> The following points demonstrate the usage of the REST API of the CiE server.
> All objects are encoded as JSON.
> Legend:
> - Methods without access restriction are marked with: **ALL**
> - Methods only usable with normal user priviliges are marked with: **RESTRICTED**
> - Methods only usable with administrator priviliges are marked with: **ADMIN**

## Authentication
> URL: `http://example.de/api/auth`

## Users
> URL: `http://example.de/api/users`

## Courses
> URL: `http://example.de/api/courses`

## Departments
> URL: `http://example.de/api/departments`

## Campuses (Locations)
> URL: `http://example.de/api/locations`

## Lecturers
> URL: `http://example.de/api/lecturers`

### GET Requests
- **Find all lecturers**: GET /api/lecturers - Returns all lecturers in a list
- **Find a specific lecturer**: GET /api/lecturers/{ID} - Returns the lecturer with the passed id

### POST Requests
- **Create lecturer**: POST /api/lecturer - Pass lecturer object and get the created lecturer in return

### PUT Requests
- **Update lecturer**: PUT /api/lecturer - Pass the lecturer object and get the updated lecturer in return

### DELETE Requests
- **Delete lecturer**: DELETE /api/lecturer/{ID} - Pass the ID of the lecturer to delete