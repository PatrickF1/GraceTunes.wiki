We have a staging environment set up where we can safely test changes and play around with data.

To begin, add the git remote for the Heroku app.
```
git remote add staging https://git.heroku.com/gtunes-staging.git
```

Deploy current (including non-master) branch to staging.
```
git push staging -f `git rev-parse --abbrev-ref HEAD`:master
```

You'll probably want to set the production app as the default app.
```
git config heroku.remote gracetunes
```
Access the app at http://gtunes-staging.herokuapp.com/.