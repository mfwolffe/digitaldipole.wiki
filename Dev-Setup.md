# Mac

### Preliminaries
1. Clone the Repository
1. Acquire preqrequisites:
    * Python 3.11.8
      * Recommended to use a version manager such as [`asdf`](https://asdf-vm.com)
    * [postgreSQL v16](https://www.postgresql.org/download/)
    * `npm` (version >= 10.5.0)
    * `node.js` (version >= 21.5.0
  
### Environment Setup
1. `cd` to the *parent directory* of the folder you cloned into
1. run `asdf local python 3.11.8`
1. Setup the venv:
    * `python -m venv chemenv`
1. Check the venv by activating:
    * `source chemenv/bin/activate`
    * If all went swimmingly, your terminal prompt should be prefixed with `chemenv`

### Installing Dependencies
1. Install requirements for backend
    * From the project directory, run `pip install -r requirements/local.txt`
1. Make your database in pgadmin4
1. MATT YOU WERE HERE !!!!
