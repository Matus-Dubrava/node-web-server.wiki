initialize new node project

`npm init`

***

update _package.json_ file

add `"start": "node server.js"` (where server.js is a name of main application) to the `script` property

issue command `npm start` to start the server

***

`git init` initialize git project

`git status` see the current git status 

create `.gitignore` file that will hold all the unnecessary files (such as `node_modules`, `package-lock.json`)

`git add [name]` reqister file/folder with git project 

`git commit -m "some commit message"` commit the changes with message `-m` flag 


***

create new repository on github

issue these commands to push project to github

`git remote add origin https://github.com/Matus-Dubrava/repo-name.git`

`git push -u origin master`

***

`heroku create` create heroku app

`git push heroku` push app to heroku

`heroku open` open app in default browser