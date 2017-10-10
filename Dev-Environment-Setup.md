# Dev Environment Setup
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
Currently, if you start up the app locally using `heroku local`, the environment settings are retrieved from your `.env` file. You will need to add your Google API key in there if you are going to test authentication.
## Useful Tools
RVM (Rbenv is fine)
* [https://rvm.io](https://rvm.io/)

SourceTree
* [https://www.sourcetreeapp.com](https://www.sourcetreeapp.com/)

Postico
* [https://eggerapps.at/postico](https://eggerapps.at/postico/)

