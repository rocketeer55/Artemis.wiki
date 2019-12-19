## Create Python3 virtual environment (Linux / MacOS)

### Prerequisites
1. Python3 is installed and updated

2. Pip (python3) is installed and updated
    
    ```sudo apt install python3-pip```

3. Current working directory is Artemis project directory

### Steps
1. Ensure pip is installed and is the latest version

    ```python3 -m pip install --user --upgrade pip```

2. Create a venv called 'env'

    ```python3 -m venv env```

3. Activate the virtual environment _(Note: VSCode can do this for you)_

    ```source env/bin/activate```

4. Install pip dependencies

    ```python3 -m pip install -r requirements.txt```

## Install PostgreSQL

### MacOS (Homebrew)
1. Install postgres package using Homebrew

    ```brew install postgres```

2. Start the postgresql service

    ```brew services start postgresql```

3. Create postgres user

    ```createuser postgres```

### Linux (Ubuntu/Debian)
1. Install postgresql server packages using apt

    ```sudo apt install postgresql postgresql-contrib```

## Create database tables
1. Run the models.py python file to create all tables

    ```python3 backend/models.py```

## For Vaadin install Node.js
1. Install nodejs using a package manager

    ```sudo apt install nodejs```
2. Install npm 

    ```sudo apt install npm```
3. Verify node.js version

    ```nodjs -v```
