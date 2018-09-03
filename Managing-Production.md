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
Copy data from production to staging
```
heroku pg:copy gracetunes::DATABASE_URL DATABASE_URL --app gtunes-staging
```