## Installing Stack
Ruby 2.4.1
* Install Rbenv to manage Rubies: `brew install rbenv`
* Run and follow the instructions of `rbenv init`
* Then install the correct version of Ruby: `rbenv install 2.4.1`

Rails 5.1.1 and rest of gems
* `gem install bundler`
* `bundle install`

Database
* `brew install postgresql`
* To have `launchd` start postgresql now and restart at login: `brew services start postgresql`
* Setup both dev and test databases: `bundle exec rails db:setup` (`bundle exec` makes sure you are using the Ruby gems specified in your `Gemfile` to run the command following it)
* If you want to seed the dev DB with test fixtures: `bundle exec rails db:fixtures:load`

Git 2 (not fully compatible with Git 1)
* [https://git-scm.com/book/en/v1/Getting-Started-Installing-Git](https://git-scm.com/book/en/v1/Getting-Started-Installing-Git)

Heroku CLI (for running the app locally and deploying)
* [https://devcenter.heroku.com/articles/heroku-command-line](https://devcenter.heroku.com/articles/heroku-command-line)

## Configuration
To control the "knobs" or settings of GraceTunes, we use a `.env` file that specifies a set of config vars. On all initialization, these values are inserted into the shell environment and the app in turns reads in these values from the environment. Here is a template `.env` file.

Use `heroku local` ([docs](https://devcenter.heroku.com/articles/heroku-local)) to start the app. The command reads config vars from `.env` file into the shell environment before initializing the app. The app in turns retrieves important values from the shell environment.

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

## Running the App
`heroku local` and then navigate to `localhost:3000`