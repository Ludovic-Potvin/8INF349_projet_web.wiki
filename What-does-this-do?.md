# Information
This page is a documentation of each file / folder in the project. When you have a question you can just read here.
You can also develop this documentation as you develop the project.

# Environment
Everything related to setting up the environment to make the app work.

## requirements.txt
**Role:** List the project dependencies
**Description:** Contain the name of all the necessary library to launch the project. When generating the python environment, the `Setup.bat` will read this file and pip install each library.

## setup.bat
**Role:** Setup the project environment
**Description:** The script that create the virtual environment. Its job is to create the `venv` folder and setup all the right dependencies.

## venv
**Role:** The python virtual environment
**Description:** Contain all the python complicated stuff. Just assume you need it in order for the project to work.
> **_IMPORTANT:_** This needs to be pointed toward in your run config, like this:
![image](https://github.com/user-attachments/assets/73c703b9-f9e8-46e9-b0f2-fce2a9b68574)

## database.py
**Role:** The python virtual environment

**Description:** Contain all the source used to create the code

[How to serialize SqlAlchemy result to JSON?](https://stackoverflow.com/questions/5022066/how-to-serialize-sqlalchemy-result-to-json)

[Convert a List to Dictionary Python](https://www.geeksforgeeks.org/python-convert-a-list-to-dictionary/)

[How To Convert Python Dictionary To JSON?](https://www.geeksforgeeks.org/how-to-convert-python-dictionary-to-json/)

[Python one-line "for" expression [duplicate]](https://stackoverflow.com/questions/1545050/python-one-line-for-expression)

[Python Pretty Print JSON](https://www.digitalocean.com/community/tutorials/python-pretty-print-json)