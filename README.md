# FastAPI

### In WSL
### Download python3.10
```
$ python3 --version
Python 3.10.12
```

### Create a virtual environment
```
$ cd myproject

# install the virtualenv, if not done
$ pip install virtualenv

# create the virtual environment (only the first time)
# note: 'python3 -m venv venv' command gets stuck in wsl
$ virtualenv venv

# activate the virtual env
$ source venv/bin/activate
```

### Install dependecies
```
$ pip install fastapi

# Fastapi needs a server to run
$ pip install uvicorn

$ pip freeze > requirements.txt
```
Note: it takes time to install the dependencies in WSL

### Run the app
```
# To run the fastapi app on localhost and with default 8000 port
$ uvicorn app:app --reload
where,
    first app is app.py file
    second app is the app instance inside the app.py file
    --reload is for automatically restarting the server when you make code changes
```

### In browser,
- http://127.0.0.1:8000/ -> Displays your API response.
- http://127.0.0.1:8000/docs -> Opens Swagger UI 
- http://127.0.0.1:8000/redoc -> Opens ReDoc