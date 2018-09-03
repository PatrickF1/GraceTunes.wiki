## Heroku Setup
```
brew install heroku
heroku login (run in root directory of folder)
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