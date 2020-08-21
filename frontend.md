<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1z9_X5uvEfuPqrVxRbAWlLlviN9PdhcCp">
</p>

## background

Div Graphs is a web application that helps visualize and understand investment portfolio data using imported transactions data. You can upload your transaction data and the data will be visualized right away under the dashboard page. Your current stocks owned, dividend earnings history and overall portfolio information are shown on this page. The frontend part of this project was developed with with React, Redux, Javascript, and Docker.

## usage

* Register and Login
<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1UIw0fZGlRGl7YWP6r5bFiNLnuSxrTXm7" height="600">
</p>


* Import CSV transaction data from TD Ameritrade [Settings Page]
<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1wtv_SeVxREdbrc2EBAg-nCt5mUj7UKmk" height="600">
</p>

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=19U1GvwZ5fUqBkF4pY0SXbCZwrx-TFn28" height="600">
</p>
- Export your transaction data by year using the Download feature under your Ameritrade transaction history.

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=12AswPcaNw2ZtZq2roJzduShL2bnw3F9k" height="600">
</p>

<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1o14xFnKFoT1LXM0ZnVNIYgniJNRjjmwE" height="600">
</p>

* Dashboard Page


* Reports Page

## development

**Setup Locally**

> Make sure backend image and container is running first.

* Install [docker](https://www.docker.com/get-started) dependency
* Clone the frontend repo to your local machine:
```sh
git clone git@github.com:invest-io/frontend.git
```
* Build and run image in the frontend directory:
```sh
# build image
docker build -t docker.pkg.github.com/invest-io/frontend/frontend:latest .
# run image
docker run --name=test -p 80:80 -td docker.pkg.github.com/invest-io/frontend/frontend:latest
```

* Application is now running on localhost:  `http://localhost/`