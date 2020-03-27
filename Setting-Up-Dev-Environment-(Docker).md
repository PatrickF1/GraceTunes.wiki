# Setting Up Dev Environment (Docker)

## Prerequisites

- [Docker](https://www.docker.com) and [Docker Compose](https://github.com/docker/compose/releases)

On macOS, you can install with Homebrew Cask:

```shell script
brew cask install docker
```

## Configuration
To control the knobs and secrets used by the app, we use a `.env` file that contains a set of key-value pairs. It is not checked into git. On app initialization, these key-value pairs are inserted into the shell environment. In turn, the app reads in these values from the environment. Here is a template `.env` file.

```
PORT=3000
RAILS_ENV=development
GOOGLE_CLIENT_ID=(ask Patrick or get your own at https://console.developers.google.com/)
GOOGLE_CLIENT_SECRET=(same as above)
SECRET_KEY_BASE=(generate your own with `bundle exec rails secret`)
WEB_CONCURRENCY=1
FEEDBACK_URL=https://docs.google.com/a/gpmail.org/forms/d/e/1FAIpQLSegoVnPJYmNTDHiCVJxBEk515GQGlVCQ_ny0ONedWdBtu7cLQ/viewform?usp=sf_link
REQUEST_SONG_URL=https://docs.google.com/forms/d/e/1FAIpQLSe4zko5wg2FfTfTGGAVENnARWfg-4AJSQqz54BlWdagBhKISA/viewform?usp=sf_link
API_USERNAME=(whatever you want)
API_PASSWORD=(whatever you want)
```
The Google config vars are used to authenticate with Google's API. You can generate your own at https://console.developers.google.com > Enable APIS > Search "Contact".

## Running

```shell script
docker-compose up
```