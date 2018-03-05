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

## Useful Commands
Copy data from production to staging
```
heroku pg:copy gracetunes::DATABASE_URL DATABASE_URL --app gtunes-staging
```