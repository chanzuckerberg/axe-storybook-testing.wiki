To work on this project, you'll need to do some setup.

## Requirements

Ensure you have the following installed

- [Node](https://nodejs.org/en/) - you can use [nodenv](https://github.com/nodenv/nodenv) to install the right version with `nodenv install`
- [Yarn](https://classic.yarnpkg.com/en/)

## Clone the project

Clone the repo by navigating to the location on your system where you want the project to live, and running

```sh
git clone git@github.com:chanzuckerberg/axe-storybook-testing.git
```

When that's done, navigate to the project directory

```sh
cd axe-storybook-testing
```

## Install project dependencies

Install the necessary development dependencies with

```sh
yarn install
```

## Setup the demo app

Run

```sh
yarn demo:setup
```

This will install the demo app's dependencies.

## Test your setup

Make sure everything is working by running any or all of the following (each command is independent, and can be ran in any order):

- `yarn demo:storybook` - Run the demo app's Storybook.
- `yarn demo` - Run axe-storybook-testing on the demo app. There should be some "failures".
- `yarn all` - Run linting, type checking, unit tests, and integration tests in one command.

### Troubleshooting

#### [Linux] I'm hitting an error "browserType.launch: Host system is missing dependencies"
You need to install some missing packages. Try
```
sudo apt-get install gconf-service libxext6 libxfixes3 libxi6 libxrandr2 libxrender1 libcairo2 \
libcups2 libdbus-1-3 libexpat1 libfontconfig1 libgcc1 libgconf-2-4 libgdk-pixbuf2.0-0 \
libglib2.0-0 libgtk-3-0 libnspr4 libpango-1.0-0 libpangocairo-1.0-0 libstdc++6 libx11-6 \
libx11-xcb1 libxcb1 libxcomposite1 libxcursor1 libxdamage1 libxss1 libxtst6 libappindicator1 \
libnss3 libasound2 libatk1.0-0 libc6 ca-certificates fonts-liberation lsb-release xdg-utils wget
```
[reference](https://techoverflow.net/2018/06/05/how-to-fix-puppetteer-error-while-loading-shared-libraries-libx11-xcb-so-1-cannot-open-shared-object-file-no-such-file-or-directory/)

#### [Linux] I can't load localhost:6006 when running Storybook

If you're using a remote development server (such as a CZI dev server), make sure you've setup your local ssh config to forward the Storybook port `~/.ssh/config`:
```
LocalForward 6007 localhost:6007
```

## And, you're done!

Congrats! You have a fully-functional development setup.