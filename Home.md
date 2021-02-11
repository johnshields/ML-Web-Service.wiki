# Emerging Technologies
#### John Shields - G00348436 

A wiki for the main assignment in Emerging Technologies...

# Assignment Brief
### Overview:
Create a web service that uses machine learning to make predictions based on the powerproduction [Data Set](https://raw.githubusercontent.com/ianmcloughlin/2020A-machstat-project/master/dataset/powerproduction.csv).
### Requirements:
  - Produce a model that accurately predicts wind turbine power output from wind speed values, as in the data set. 
    - Jupyter notebook that trains a model using the data set

  - Develop a web service that will respond with predicted power values based on speed values sent as HTTP requests. 
    - Python script that runs a web service based on the model, as above.
    -  Dockerfile to build and run the web service in a container.
***

# Development Environment 
* OS Name: Microsoft Windows 10 
* [Python 3.8](https://www.python.org/downloads/) 
* Jupyter Notebook
* PyCharm 2020.3.2 (Professional Edition)

# Run the Project
## How to run the Jupyter Notebook:
### From Github
View the Jupyter Notebook [here](https://github.com/johnshields/EMT_PROJECT/blob/main/project_files/train-model/train-model.ipynb). All the cells should run automatically.
***
### From Jupyter Notebook

### Requirements
* [Git](https://git-scm.com/downloads)

Open a directory of your choice in Command-Line and enter:
```cmd
$ git clone https://github.com/johnshields/EMT_PROJECT
 ```
* [Python 3.8 (works with Tensorflow)](https://www.python.org/downloads/) 
  - with [PIP](https://pypi.org/project/mcculw/)
* [Jupyter Notebook](https://jupyter.org/install)

##### Install with pip
```cmd
$ pip install notebook
```
##### Run the Jupyter Notebook:
Open the repository directory in Command-Line and enter:
```cmd
$ cd project_files\train_model
$ jupyter notebook
```
***

## How to run the Web Service:
### Requirements
* [Git](https://git-scm.com/downloads)

Open a directory of your choice in Command-Line and enter:
```cmd
$ git clone https://github.com/johnshields/EMT_PROJECT
 ```
* [Python 3.8 (works with Tensorflow)](https://www.python.org/downloads/) 
  - with [PIP](https://pypi.org/project/mcculw/)

* Flask
```cmd
$ pip install -U Flask
```
* Tensorflow 2.4.0
```cmd
$ pip install tensorflow
```
* NumPy
```cmd
$ pip install NumPy
```
##### Run the Web Service:
Open the repository directory in Command-Line and enter:
```cmd
$ cd project_files\web_service
$ set FLASK_APP=web_service.py && python -m flask run
```
* Running on http://127.0.0.1:5000/

## Docker Image
### Requirements
* [Git](https://git-scm.com/downloads)

Open a directory of your choice in Command-Line and enter:
```cmd
$ git clone https://github.com/johnshields/EMT_PROJECT
 ```
* [Docker Desktop](https://www.docker.com/get-started)
##### Build and Run the Docker Image:
Open the repository directory in Command-Line and enter:
```cmd
$ cd project_files\web_service
$ docker build . -t model_playground
$ docker run -d -p 5000:5000 model_playground
```