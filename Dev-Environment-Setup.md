# Dev Environment Setup
## Stack
Ruby 2.2.5
* Install RVM and run `rvm install ruby-2.2.5` OR
* Install Rbenv and run `rbenv install 2.2.5`

Rails 4.2.6 and rest of gems
* `gem install bundler`
* `bundle install`

PostgreSQL 9.5.3
* `brew install postgresql`
* `createdb tunes_dev`
* `createdb tunes_test`
* `rake db:schema:load`
* `rake db:fixtures:load` (only if you want to seed your DB with test fixtures)

Git 2 (not fully compatible with Git 1)
* [https://git-scm.com/book/en/v1/Getting-Started-Installing-Git](https://git-scm.com/book/en/v1/Getting-Started-Installing-Git)

Heroku CLI (for running the app locally and deployment)
* [https://devcenter.heroku.com/articles/heroku-command-line](https://devcenter.heroku.com/articles/heroku-command-line)

## Configuration
Currently, if you start up the app locally using `heroku local`, the environment settings are retrieved from your `.env` file. You will need to add your Google API key in there if you are going to test authentication.
## Useful Tools
RVM (Rbenv is fine)
* [https://rvm.io](https://rvm.io/)

SourceTree
* [https://www.sourcetreeapp.com](https://www.sourcetreeapp.com/)

Postico
* [https://eggerapps.at/postico](https://eggerapps.at/postico/)

