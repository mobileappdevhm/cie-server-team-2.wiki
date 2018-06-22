![Sprint 3 Release Header](https://github.com/mobileappdevhm/cie-server-team-2/blob/master/res/pages/sprint-3-header.png)

Sprint 3 is over and a new version has been released! WOoOH!

# What has been achieved?
There were a whole bunch of issues to be resolved for this Sprint and we have managed to get all done!

## Features

### Course lottery
The course lottery has been implemented, so when a course is overbooked some users get randomly kicked out of them until the course selections match the available slots.

### Course import
We needed a possibility to import Courses in English from existing sources. There were two sources: XML from hm.edu and NINE (nine.wi.hm.edu). The options are available in the course management.

![Course import image](https://github.com/mobileappdevhm/cie-server-team-2/blob/master/res/pages/import_courses.png)

### Firebase Data messages in case server data changed
The server is now sending data notifications to all clients in case a resource on the server has been changed (course, lecturer, campus, department) so all clients are always up-to-date!

### Firebase Notifications to individual users
We are now able to send notifications not only to all users but to individual ones! So the result of the course lottery is send to each user so everyone gets their courses immediately.

### Password Reset
Users are now able to reset their password using their E-Mail. They get a code sent via email and can change the password using a HTTP Request.

### Color picker for department colors
A color picker is available for the departments to choose the colors.

![Color picker](https://github.com/mobileappdevhm/cie-server-team-2/blob/master/res/pages/color-picker.png)

### GDPR Ready
We added a privacy notice in the settings page of the app.

### Mii Channel Background music
... added because we need some relaxing music in the management interface.

## Under the hood
A lot changed under the hood of the server, so the server is way more stable and a lot of bugs have been fixed.

### Campus objects
Campus objects now store a image of the campus on the server and the latitude and longitude (For google maps).

### Google Maps API Token
... can now be retrieved from the server for the clients to show the campuses.

### Documentation of the REST API
... is now available via http://HOST/swagger-ui.html, so that everyone is able to lookup anything the server offers in functionality.

### Unit testing
We added "basic" Unit testing for POJOs, so that Jackson (de)serialization is working properly.

