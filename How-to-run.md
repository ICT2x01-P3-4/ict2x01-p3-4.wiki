## How to run

### Prerequisite

Please ensure you have the following installed before cloning and running this repository.  
[![python](https://img.shields.io/badge/python-%3E%3D%20v3-blue?style=for-the-badge&logo=python)](https://www.python.org/downloads/)
[![flask](https://img.shields.io/badge/flask-%3E%3D%20v2-blue?style=for-the-badge&logo=flask)](https://flask.palletsprojects.com/en/2.0.x/)
[![npm](https://img.shields.io/badge/npm-%3E%3D%20v15-blue?style=for-the-badge&logo=npm)](https://nodejs.org/en/download/)
[![pip](https://img.shields.io/badge/pip-%3E%3D%20v21-blue?style=for-the-badge&logo=python)](https://pip.pypa.io/en/stable/cli/pip_download/)

<a name="how-to-run"></a>

### Clone the repository

1. Navigate to your desired directory and open a new terminal window.
2. Run the following command: `git clone https://github.com/ICT2x01-P3-4/ict2x01-p3-4.git`.

### Configure project and install dependencies

1. Navigate to the root directory of the project.
2. Set up virtual env with `py -3 -m venv venv` for **Windows**, and `python3 -m venv venv` for **Linux or MacOS** on the terminal.
3. To activate the virtual environment type `venv\Scripts\activate.bat` in for .**Windows**, and `source venv/bin/activate` for **Linux or MacOS**
4. Install the dependencies with `pip install -r requirements.txt`
5. Navigate into app > static and run `npm install` to install tailwindcss.
6. Create a `.env` file and copy other the content from `.env.example` (the values will be shared privately within the group).
7. Copy these 2 commands and execute it in your terminal.

```
# For CMD Users
set FLASK_APP=carstep
set FLASK_ENV=development

# For Powershell Users
$env:FLASK_ENV = "development"
$env:FLASK_APP = "carstep"

# For Bash Users
export FLASK_APP=carstep
export FLASK_ENV=development
```

### Run the application

1. Navigate to the root directory of the project.
2. Execute the command `flask run` in your terminal.
3. Open the browser and navigate to http://localhost:5000.

### Project Structure

Below is a tree view of the project structure that is generated with the following command:  
`tree -I 'env*|__pycache__|flask_session*|test_data|node_modules*|docs*|*.md'`

```
.
├── app
│   ├── __init__.py
│   ├── apis
│   │   ├── admin_api.py
│   │   ├── car_api.py
│   │   ├── freestyle_api.py
│   │   └── puzzle_api.py
│   ├── controllers
│   │   ├── admin_controller.py
│   │   └── app_controller.py
│   ├── dataseeder.py
│   ├── db.py
│   ├── models
│   │   ├── __init__.py
│   │   ├── car_model.py
│   │   ├── entities
│   │   │   ├── car_entity.py
│   │   │   ├── puzzle_entity.py
│   │   │   ├── step_entity.py
│   │   │   └── user_entity.py
│   │   ├── puzzle_model.py
│   │   ├── queue_model.py
│   │   └── user_model.py
│   ├── routes
│   │   ├── admin_bp.py
│   │   ├── api_bp.py
│   │   └── app_bp.py
│   ├── static
│   │   ├── css
│   │   │   ├── 404.css
│   │   │   └── main.css
│   │   ├── js
│   │   │   ├── adminProfile.js
│   │   │   ├── adminPuzzle.js
│   │   │   ├── createpuzzle.js
│   │   │   ├── editpuzzle.js
│   │   │   ├── freestyle.js
│   │   │   ├── puzzle.js
│   │   │   ├── tutorial.js
│   │   │   └── viewPuzzle.js
│   │   ├── package-lock.json
│   │   ├── package.json
│   │   └── src
│   │       └── tailwind.css
│   └── templates
│       ├── 404.html
│       ├── admin
│       │   ├── create_puzzle.html
│       │   ├── edit_puzzle.html
│       │   ├── index.html
│       │   ├── login.html
│       │   ├── profile.html
│       │   ├── puzzle.html
│       │   └── view_puzzle.html
│       ├── freestyle_mode.html
│       ├── index.html
│       ├── puzzle_mode.html
│       ├── shared
│       │   ├── base.html
│       │   ├── nav.html
│       │   └── wave.html
│       └── user_home.html
├── carstep.py
├── config.py
├── config.py.example
├── .env
├── .env.example
├── requirements.txt
└── test_coverage.py
```
