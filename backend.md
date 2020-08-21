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
   - POST http://localhost:4000/users/register
   - POST http://localhost:4000/users/authenticate
   - DELETE http://localhost:4000/users/:id
- Data route
   - GET http://localhost:4000/data/upload
   - GET http://localhost:4000/data/upload
   - GET http://localhost:4000/data/upload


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