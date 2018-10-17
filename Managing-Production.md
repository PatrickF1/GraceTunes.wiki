## Heroku Setup
First, install the Heroku CLI and login
```
brew install heroku
heroku login
```
Then, link the local repository to Heroku by running this in the root directory of the repository
```
heroku git:remote -a gracetunes
```

## Deployment
```
git push heroku
```
If there are DB migrations to be run
```
heroku run rails db:migrate
heroku restart
```
## Useful Commands
Set config vars using this command. Remember that whenever config vars are changed, the app is automatically restarted.
```
heroku config:set KEY1=VALUE1 KEY2=VALUE2
```

`psql` into the production database
```
heroku pg:psql
```