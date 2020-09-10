You have two options to setup the development environment:

1. Use the `install_dependencies_development` script
2. Install everything that needed manually 

## Get the Cockpit Source Code 

1. Clone the repository: `git clone https://github.com/hyrise/Cockpit.git`
2. Enter the Cockpit directory: `cd Cockpit`

## Get the Hyrise Database ready 

Please check out the following guide: 

https://github.com/hyrise/Cockpit/wiki/Hyrise-Things

## Install script 

The install script will set up the development environment. Simply run: 

`./install_dependencies_development.sh `

After you run the script you need to restart the session. For that run:

`exec "$SHELL"`

The script will install all packages (python, node) and set up a pipenv (https://github.com/pypa/pipenv).

## Install manually 

First of all, you need to set up an influx database: 

https://docs.influxdata.com/influxdb/v1.8/introduction/install/

### Backend setup

You may need to install a different python version (`3.8.5`, e.g. using [`pyenv`](https://github.com/pyenv/pyenv#installation)).
Installing pyenv can be done with the following commands:


<details>
<summary>macOS</summary>

```bash
brew install pyenv
```

</details>

<details>
<summary>Ubuntu</summary>

```bash
# Update package list
sudo apt-get update

# Dependencies commonly missing, causing issues with pyenv
sudo apt-get install -y python-pip make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl git

# Pyenv install script
curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash
```

Put the following in your `.bashrc` (or `.zshrc`, etc.):

```bash
export PATH="/home/$USER/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```

Restart your shell:

```bash
exec "$SHELL"
```

</details>

Subsequently, the required version of Python can be installed and set with:

```bash
# Install Python 3.8.5
pyenv install 3.8.5

# Set the local (directory) Python version to 3.8.5
cd Cockpit
pyenv local 3.8.5
```
Since there is a dependency for [`psycopg2`](http://initd.org/psycopg/docs/install.html), you may need to run the following commands:

<details>
<summary>macOS</summary>

```bash
brew install libpq postgresql
```

</details>

<details>
<summary>Ubuntu</summary>

```bash
sudo apt-get install libpq-dev
```

</details>

Now, initialize and sync your virtual environment:

```bash
python -m pip install pipenv
exec "$SHELL"
pipenv --three --python=`python --version`
pipenv sync
```

#### Developer setup

Run the following commands to bootstrap your developer environment.

```bash
pipenv sync --dev

# Please make sure you enable the pre-commit hooks:
pipenv run pre-commit install
```

##### [`pre-commit`](https://github.com/pre-commit/pre-commit) hooks

If you want to run the pre-commit hooks manually without commiting, simply run:

```bash
pipenv run pre-commit
```

*The hooks will run on all files that you added via `git add`.*
### Frontend setup 

The frontend part uses the Vue Composition API (https://composition-api.vuejs.org/), TypeScript (https://www.typescriptlang.org/) and Vuetify as Material Design Framework (https://vuetifyjs.com/de-DE/).

#### Initial Setup

Before starting the server, you need to locally install all dependencies of the project by running:

```
npm install
```

To connect to a running backend, you need to create a `.env` file in the frontend top level folder with your custom configuration. An example structure can be found in `.env.example`. To reset your config to the default connection or create a `.env` with the default values just run `npm run reset:config`.

#### Development

To start the server for development with hot-reloads, run:

```
npm run serve
```



## Using the development environment  

### Backend 

#### Pipenv
For the backend development (all python code) we are using `pipenv` (https://github.com/pypa/pipenv).
`pipenv` aims to combine `Pipfile`, `pip` and `virtualenv` into one command on the command-line. The virtualenv directory typically gets placed in `~/.local/share/virtualenvs/XXX`, with `XXX` being a hash of the path of the project directory. This is different from `virtualenv`, where the directory is typically in the current working directory. `pipenv` is meant to be used when developing Python applications (as opposed to libraries).

#### Access virtual environment

You ca access the virtual environment created by `pipenv` via the command `pipenv shell`. In this environment you can run the console scripts from the `setup.py` file to start the components. You can run (by just typing in the command line): 


* `cockpit-backend` to start the WSGI component (Flask).
* `cockpit-manager` to start the manager component.
* `cockpit-generator` to start the generator.
* `cockpit` to start all backend components (WSGI, manager, generator) managed by on process.

#### Environment variables

You can create a `.env` to set your own environment variables. For example you could change the Port of the backend. You can have a look at the `.env.example`. To see the default values have a look at `hyrisecockpit.settings.py`

#### Hooks 

If you want to run the pre-commit hooks manually without commiting, simply run:

`pipenv run pre-commit`

This will trigger all configured pre-commit hooks, most notably:

- Python utility [`isort`](https://github.com/timothycrosley/isort), to sort imports alphabetically, and automatically separated into sections.
- Python code formatter [`black`](https://github.com/psf/black).
  Blackened code looks the same regardless of the project you're reading.
  Formatting becomes transparent after a while and you can focus on the content instead.
- Python utility [`flake8`](https://github.com/PyCQA/flake8), with plugins [`pep8-naming`](https://github.com/PyCQA/pep8-naming) and [`flake8-bugbear`](https://github.com/PyCQA/flake8-bugbear).
- Python utility [`pydocstyle`](https://github.com/PyCQA/pydocstyle), a static analysis tool for checking compliance with Python docstring conventions.
- Python utility [`bandit`](https://github.com/PyCQA/bandit), a tool designed to find common security issues in Python code.

##### Failing hooks

If some hooks fail, you will not be able to commit.
You may bypass this by using the `git commit --no-verify`, but it's a good practice to avoid bypassing it.
Instead, add the edits made by e.g. `isort` or `black` to the staging area, and commit with the pre-commit hooks passing.
Some hooks, however, require you to change files manually, e.g. `flake8` warning you of an unused variable.

##### Running a specific hook

You can run a single hook by running:

```bash
pipenv run pre-commit hook-id
```

The id of the hook can be found in the [`.pre-commit-config.yaml`](.pre-commit-config.yaml) file.

##### Running hooks on all files

You can run all the pre-commit hooks on all files by running:

```bash
pipenv run pre-commit run --all-files
```

#### Tests

You can run all tests with:

```bash
pipenv run pytest
```
#### System tests 

For a detailed explanation of how to run system tests please have a look at https://github.com/hyrise/Cockpit/wiki/System-Tests .

### Frontend 

#### Linting

To automatically lint all files, run:

```
npm run lint
```

#### Testing

The frontend uses Cypress (https://www.cypress.io/) for UI/E2E-Testing. To start all tests with UI, run:

```
npm run test:e2e
```

To disable UI and execute all tests in headless mode, run: `npm run test:e2e:headless`
All of the tests are using a backend stub with mocked responses. This backend stub can also be used for development purposes by mocking all network requests in a local node server. To start this test server, execute the following steps:

```
cd Cockpit/hyrisecockpit/frontend/devServer
```

```
npm install
```

```
npm start
```

The server runs at `http://127.0.0.1:3000/` per default. To connect to this server in your frontend app, replace the backendUrl in the top level `config.ts`. To run all tests against this server execute `npm run test:e2e:stubless` or `test:e2e:headless:stubless`.

## Quick Fix

### Backend 

If you change something in the `setup.py` for example add a new console script please run: 

1. `pipenv --rm`
2. `pipenv --three install`
3. `pipenv sync --dev`

If you have problems with the hooks the problem can be that the hooks in GitHub actions have a different version than the hooks on your machine. You can for example check the version of the `black` with `black --version`, if the version is different to the version defined in `requirements-dev.txt` try to run `pipenv --rm`, `pipenv --three install` and then `pipenv sync --dev`.