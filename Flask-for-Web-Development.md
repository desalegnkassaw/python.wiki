# Flask for web development 

steps to set up a flask
1. install the virtual environment(pip virtualenv)
2. create project directory(mkdir project name3)
3.change the directory(cd project name)
4.create virtual environment there(virtualenv name of the environment)
5.activate the created environment(name of the enviroment\scripts\activate)
6.then install flask(pip install Flask)
# congratulation Flask is installed on your device

# to check the flask
***
 from flask import Flask
app= Flask(_name_)
@app.route('the link')
def fun_name():
     return 'hello web world'
if name == _'main_'
      app.run(debug= True)


***
# you can make its dynamic by inserting a variable on it 

from flask import Flask
app= Flask(_name_)
@app.route('the link/<name>')
def fun_name(name):
     return 'hello web:%s' % name
if name == _'main_'
      app.run(debug= True)

***
# or if you want to restrict the type of the parameter to be inserted

from flask import Flask
app= Flask(_name_)
@app.route('the link/int:<ID>')
def fun_name():
     return 'hello web world:%d'%ID
if name == _'main_'
      app.run(debug= True)


***


