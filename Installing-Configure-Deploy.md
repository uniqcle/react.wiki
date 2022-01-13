

```js
nmp init  //Initialize
npm install bootstrap // install package
nmp install // without node-modules. Главное чтобы был package.json
npm install -g create-react-app //install globally 

// Prepare folder
npx create-react-app my-app
cd my-app
npm start

//Extentions VS
simple react snippets
prettier
```

### Installing package

```
npm add bootstrap@next
npm i bootstrap@4.1.1 font-awesome@4.7.0
```

### Deploy Firebase

```js
npm install -g firebase-tools //Поддержка CLI от Firebase
npm run build 
firebase login // login google
firebase init  // configure
firebase deploy
```

### Deploy Heroku

> Production Builds

```
npm run build

npm i -g serve    //install light server for test
serve -s  build   //test build

heroku cli //install
heroku login

//MongoDB in the Cloud
mlab.com
mongodb+srv://user1:<password>@vidly.7g6sm.mongodb.net/test


//Creating a Git Repo
git init
git add *
git commit -m "first commit"

//Deploy back on heroku
heroku create vidly-api-uniqcle // https://vidly-api-uniqcle.herokuapp.com/ | https://git.heroku.com/vidly-api-uniqcle.git
git push heroku main
heroku open 
heroku logs //  'MongoNetworkError: failed to connect to server...

//config/default.json
heroku config:set vidly=mongodb+srv://user1:12345@vidly.7g6sm.mongodb.net/vidly
 "db":"vidly"  //custom-environment-variables.json
git add *
git commit -m
git push heroku main
```

> Deploy front

```js
.env.production
REACT_APP_API_URL=https://vidly-api-uniqcle.herokuapp.com/api

//correct services

//httpService.js
axios.defaults.baseURL = process.env.REACT_APP_API_URL;

npm run build
serve -s build

//need git add/commit 
//heroku buildpack for create-react-app
https://github.com/mars/create-react-app-buildpack

heroku create  --buildpack https://github.com/mars/create-react-app-buildpack.git

git push heroku main
heroku open
```
