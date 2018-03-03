## Stack
Ruby 2.4.1
* Install RVM and run `rvm install ruby-2.4.1` OR
* Install Rbenv and run `rbenv install 2.4.1`

Rails 5.1.1 and rest of gems
* `gem install bundler`
* `bundle install`

PostgreSQL 9.5.3
* `brew install postgresql`
* `rails db:setup` (will setup both dev and test db)
* `rails db:fixtures:load` (only if you want to seed your DB with test fixtures)

Git 2 (not fully compatible with Git 1)
* [https://git-scm.com/book/en/v1/Getting-Started-Installing-Git](https://git-scm.com/book/en/v1/Getting-Started-Installing-Git)

Heroku CLI (for running the app locally and deployment)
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
```
## Useful Tools
RVM (Rbenv is fine)
* [https://rvm.io](https://rvm.io/)

SourceTree
* [https://www.sourcetreeapp.com](https://www.sourcetreeapp.com/)

Postico
* [https://eggerapps.at/postico](https://eggerapps.at/postico/)

## Heroku Setup (Admin only)
```
brew install heroku
heroku login (run in root directory of folder)
heroku git:remote -a gracetunes
```