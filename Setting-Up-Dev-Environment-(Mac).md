## Installing Stack
Ruby 2.4.1
* Install Rbenv to manage Ruby installations and gems: `brew install rbenv`
* Then install the correct version of Ruby: `rbenv install 2.4.1`

Rails 5.1.1 and rest of gems
* `gem install bundler`
* run and follow the instructions of `rbenv init`
* `bundle install`

Database
* `brew install postgresql`
* `brew services start postgresql` (to have `launchd` start postgresql now and restart at login)
* `rails db:setup` (will setup both dev and test db)
* `rails db:fixtures:load` (only if you want to seed your DB with test fixtures)

Git 2 (not fully compatible with Git 1)
* [https://git-scm.com/book/en/v1/Getting-Started-Installing-Git](https://git-scm.com/book/en/v1/Getting-Started-Installing-Git)

Heroku CLI (for running the app locally and deploying)
* [https://devcenter.heroku.com/articles/heroku-command-line](https://devcenter.heroku.com/articles/heroku-command-line)

## Configuration
Use `heroku local` ([docs](https://devcenter.heroku.com/articles/heroku-local)) to start the app. The command reads config vars from `.env` file into the environment before initializing the app.
Here is a template `.env` file with all of the necessary config vars.
```
PORT=3000
RAILS_ENV=development
GOOGLE_CLIENT_ID=(ask Patrick or get your own)
GOOGLE_CLIENT_SECRET=(ask Patrick or get your own)
SECRET_KEY_BASE=(generate your own with rails secret)
WEB_CONCURRENCY=1
FEEDBACK_URL=https://docs.google.com/a/gpmail.org/forms/d/e/1FAIpQLSegoVnPJYmNTDHiCVJxBEk515GQGlVCQ_ny0ONedWdBtu7cLQ/viewform?usp=sf_link
REQUEST_SONG_URL=https://docs.google.com/forms/d/e/1FAIpQLSe4zko5wg2FfTfTGGAVENnARWfg-4AJSQqz54BlWdagBhKISA/viewform?usp=sf_link
```