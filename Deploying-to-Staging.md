We have a staging environment set up where we can safely test changes and play around with data.

To begin, add the git remote for the Heroku app.
```
git remote add staging https://git.heroku.com/gtunes-staging.git
```

Deploy current (including non-master) branch to staging.
```
git push staging -f `git rev-parse --abbrev-ref HEAD`:master
```

Now that there are two Heroku apps connected, many heroku apps will require you to specify which app you want to run the command on. To avoid this, you can set the production app as the default app.
```
git config heroku.remote gracetunes
```
Copy data from production to staging
```
heroku pg:copy gracetunes::DATABASE_URL DATABASE_URL --app gtunes-staging
```
Access the app at http://gtunes-staging.herokuapp.com/.