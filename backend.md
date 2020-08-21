<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1z9_X5uvEfuPqrVxRbAWlLlviN9PdhcCp">
</p>

---

## Background

Div Graphs is a web application that helps you visualize and comprehend your investment portfolio using imported transaction data. Through the UI, the user uploads transaction data, which is sent to the NodeJS server and is then handled and stored in the PSQL database. PSQL commands are used to pull certain parts of the data to be displayed in the frontend.  The IEX Trading API was used to get the most recent open and close price for stocks. The backend part of this project was developed with with Node JS, Javascript, PSQL and Docker.

---

## Usage
**Routes**
> By default the server is running on http://localhost:4000
- Users route
   - GET http://localhost:4000/users/
     - Gets all users data.
   - GET http://localhost:4000/users/:id
     - Gets specific users with the id from the url parameter (id).
   - POST http://localhost:4000/users/register
     - Request body consists of { firstName, lastName, username, password }, which is inserted as a new users into the users table.
   - POST http://localhost:4000/users/authenticate
     - Request body consists of { username, password }.  The username and password is queried and if a result if found, a JWT token is generated and sent back.
   - DELETE http://localhost:4000/users/:id
     - Using the id provided in the url id parameter, the user with that ID is deleted.
- Data route
   - POST http://localhost:4000/data/upload
   - GET http://localhost:4000/data/years/:id
   - DELETE http://localhost:4000/data/delete
   - GET http://localhost:4000/data/dashboard/:id
   - GET http://localhost:4000/data/reports/:id
   - POST http://localhost:4000/data/dividend

<br />

**PSQL Database Table Structure**
<p align="left">
  <img src="https://drive.google.com/uc?export=view&id=1zHD-fIz4oyTfp0gYaf1cH67tg26iTKIi/" height="650">
</p>



---

## Development

**Setup Locally**

* Install [psql](https://www.postgresql.org/download) dependency
* Install [docker](https://www.docker.com/get-started) dependency
* Clone the backend repo to your local machine:
```sh
git clone git@github.com:invest-io/backend.git
```
* Start the containers with the docker compose:
```sh
cd db/
docker-compose up -d
```
* In the backend directory, install dependencies with yarn and start backend application server.
```sh
yarn
yarn start
```
> By default the server is running on http://localhost:4000