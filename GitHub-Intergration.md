# GitHub Intergration

Our [Deployed Application](http://adopse-imdb.herokuapp.com/) can be very easily be updated by its provided **GitHub Intergration** from Heroku.
This can be done just by using a **few simple commands!**

### Create a new Git repository
Initialize a git repository in a new or existing directory
```
$ cd my-project/
$ git init
$ heroku git:remote -a your-project-name
```
### Deploy your application by running the follow command!
Commit your code to the repository and **deploy it to Heroku using Git.**
```
$ git add .
$ git commit -am "make it better"
$ git push heroku master
```