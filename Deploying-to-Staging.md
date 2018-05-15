https://devcenter.heroku.com/articles/multiple-environments#managing-staging-and-production-configurations

Deploy current (including non-master) branch to staging.
```
git push staging -f `git rev-parse --abbrev-ref HEAD`:master
```