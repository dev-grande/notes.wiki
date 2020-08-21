<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1z9_X5uvEfuPqrVxRbAWlLlviN9PdhcCp">
</p>

## background

Div Graphs is a web application that helps visualize and understand investment portfolio data using imported transactions data. You can upload your transaction data and the data will be visualized right away under the dashboard page. Your current stocks owned, dividend earnings history and overall portfolio information are shown on this page. The transaction data is organized in the reports page.  The frontend part of this project was developed with with React, Redux, Javascript, and Docker.

## usage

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