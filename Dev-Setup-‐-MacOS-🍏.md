## Preliminaries
1. Clone the Repository
1. Acquire preqrequisites:
    * Python 3.11.8
      * Recommended to use a version manager such as [`asdf`](https://asdf-vm.com)
    * [postgreSQL v16](https://www.postgresql.org/download/)
    * `npm` (version >= 10.5.0)
    * `node.js` (version >= 21.5.0
  
## Environment Setup
1. `cd` to the *parent directory* of the folder you cloned into
1. run `asdf local python 3.11.8`
1. Setup the venv:
    * `python -m venv chemenv`
1. Check the venv by activating:
    * `source chemenv/bin/activate`
    * If all went swimmingly, your terminal prompt should be prefixed with `chemenv`

## Setting up the Backend
1. Install requirements for backend
    * From the project directory, run `pip install -r requirements/local.txt`
1. Make your database in pgadmin4
    * Life is easier with [peer auth](https://www.postgresql.org/docs/current/auth-peer.html#AUTH-PEER)
1. Make migrations/migrate:
```
./manage.py makemigrations
./manage.py migrate
```
If the above fails, try prefixing with `python`/`python3`:
```
python3 manage.py makemigrations
python3 manage.py migrate
```
4. Create a superuser by following the prompts:
    * `./manage.py createsuperuser`
5. Make sure all is swell by running `./manage.py runserver`. Your output should look something like the following:
```
System check identified no issues (0 silenced).
May 08, 2024 - 09:02:41
Django version 4.2.11, using settings 'config.settings.local'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```

## Setting up the Frontend
1. `cd` into `dipole/frontend`
1. run `npm install`. Your output should look similar to the following:
```
(chemenv) λ Matthews-MacBook-Air frontend → λ git main → npm install

added 319 packages, and audited 320 packages in 2s

105 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

## Running the Site Locally
1. With all that done you should be able to run the following commands to get the site up and running on `localhost`
    1. from the project directory, `./manage.py runserver`
    1. from the frontend, `npm run autobuild`
1. If all went well, you should be able to navigate to `localhost:8000` in firefox and see the site up and running.

## Quotidian
1. Activate the venv:
    * `source chemenv/bin/activate`
1. Run the server:
    * `./amanage.py runserver`
1. Launch the frontend:
    * `cd dipole/frontend && npm run autobuild`
