## Polling app

Basic polling app using Nodejs.

In this application will let user to

    * Create new poll with multiple choices.
    * Allow user to vote.
    * Show the vote count updates live.
    * Ability to view aggregated report of the poll


### Technologies used
* [Nodejs](https://nodejs.org/en/)
* [Express](http://expressjs.com/)
* [socket.io](http://socket.io/)
* ~~[RethinkDB](https://www.rethinkdb.com/)~~ [MongoDB](https://mongodb.com/)

### Setting up the dev environment
*to set the dependencies
`npm install --save express mongoose socket.io async body-parser`
or
`npm install`


### how to run the app
`node app.js`

the app will be running in `http://localhost:3000`

The app will contain [HTTP routes](https://expressjs.com/en/guide/routing.html)
`http://localhost:3000/polls`

Following HTTP routes are used to handle the workings of the application.

    *GET /polls – Should return all polls.
    *POST /polls – Should create new poll.

### How to test the app

[More details](Testing)

more details have to be added..