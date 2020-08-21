<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1z9_X5uvEfuPqrVxRbAWlLlviN9PdhcCp">
</p>

---

## Background

Div Graphs is a web application that helps visualize and understand investment portfolio data using imported transactions data. You can upload your transaction data and the data will be visualized right away under the dashboard page. Your current stocks owned, dividend earnings history and overall portfolio information are shown on this page. The frontend part of this project was developed with with React, Redux, Javascript, and Docker.

---

## Usage

### Register and Login
<p align="left">
  <img src="https://drive.google.com/uc?export=view&id=1UIw0fZGlRGl7YWP6r5bFiNLnuSxrTXm7" height="600">
</p>
  
<br />

### Import CSV transaction data from TD Ameritrade [Settings Page]

<br />

**TD Ameritrade download CSV**
* Export your transaction data by year to a .csv using the 'Download' feature under your TD Ameritrade History and Statements.
<p align="left">
  <img src="https://drive.google.com/uc?export=view&id=1_lhrSOvZsH3gorflFFKG4oLMu2DSkVjo" height="370">
</p>
<br /><br />

**Settings Page > Data Import and Edit**
<br />

  - Using the .csv file that you downloaded from Ameritrade, you can import the file under "DATA IMPORT" by:
      - Click and selecting the file 
      - Drag and dropping the file
  - Once uploaded, the years corresponding to the file should show in the "EDIT DATA" section.

<p align="left">
  <img src="https://drive.google.com/uc?export=view&id=1ev172uFsCBz3D410qfo8W5Gjha85A67Y" height="600">
</p>

<br />

### Overview of transaction data [Dashboard Page]
<p align="left">
  <img src="https://drive.google.com/uc?export=view&id=1Nf_3mpI8K8UWGHu-e8-_SBF67hVWpnjA" height="700">
</p>

<br />

### View transactions and export data [Reports Page]
<p align="left">
  <img src="https://drive.google.com/uc?export=view&id=1ngco-o0Pj2OcjTdpksrZgBGg3SwC5UQL" height="400">
</p>

<br />

---

## Development

### Setup Locally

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