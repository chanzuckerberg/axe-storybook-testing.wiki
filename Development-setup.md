To work on this project, you'll need to do some setup.

## Requirements

Ensure you have the following installed

- [Node](https://nodejs.org/en/)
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

This will install the demo app's dependencies and run `yarn link` in the right directories to make the demo app use the local project.

## Test your setup

Make sure everything is working by running any or all of the following (each command is independent, and can be ran in any order):

- `yarn demo:storybook` - Run the demo app's Storybook.
- `yarn demo` - Run axe-storybook-testing on the demo app. There should be some "failures".
- `yarn test` - Run linting, type checking, unit tests, and integration tests in one command.

## And, you're done!

Congrats! You have a fully-functional development setup.
