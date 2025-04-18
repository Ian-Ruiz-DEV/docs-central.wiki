# 🚀 Poetry with Python
This repository contains a complete and practical guide to learn how to use **[Poetry](https://python-poetry.org/)**. 

🛠️ A tool for managing dependencies and virtual environments in Python projects.
<a name="readme-top"></a>

## 📁 Table of Contents

- [Poetry (Dependency Manager)](#poetry-dependency-manager)
  - [Requirements](#requirements)
  - [Installation steps](#installation-steps)
- [Running the Project](#running-the-project)
- [Useful resources](#useful-resources)
  - [Python](#python)
  - [VSCode](#vscode)
  - [Git](#git)

## Poetry (Dependency Manager)

### Requirements

- 📦 VSCode ([official installation](https://code.visualstudio.com/docs/setup/setup-overview))
- 📦 Python 3.9 or higher ([official installation](https://www.python.org/downloads/))
- 📦 Pip ([official installation](https://pip.pypa.io/en/stable/installation/))
- 📦 Poetry ([official installation](https://python-poetry.org/docs/#installation))

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Installation steps

**1.** Install VSCode (skip if already installed)

➡️ [Download from official website](https://code.visualstudio.com/download)

**2.** Install Python (skip if already installed)

➡️ [Download from official website](https://www.python.org/downloads/)

**3.** Verify that pip (Python's Package Manager) is installed

```bash
pip --version
```
***Note:*** In case it is not installed by default, do the following [Installation guide](https://pip.pypa.io/en/stable/installation/)

**4.** Install poetry

```
  pip install poetry
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Running the Project

**1.** Clone the repo

  ```
  git clone https://github.com/repo
  ```

**2.** Navigate to the root folder and create a virtual environment with poetry.

```
  poetry config virtualenvs.in-project true
```

**3.** Make sure you choose the Python interpreter that has the name `('.venv': Poetry)` for your Visual Studio Code.

  ```
  poetry env use python
  ```

**4.** Setting Python Virtual Environment for VSCode

🚨***Important:*** You must select the Python interpreter for your Visual Studio Code workspace so that it can recognize the packages installed in your Poetry virtual environment.


- Open the Command Palette `ctrl + shift + p`

The command presents a list of environment types: Venv or Conda.
    
![Command palette](/images/command_palette.png)

- Then type **"Python: Select Interpreter"** and press enter:

![Select interpreter](/images/select_interpreter.png)
  
- Finally in the dropdown, choose the Python interpreter that has the name `('.venv': Poetry)` and you are done

![Choose interpreter](/images/choose_interpreter.png)

***Note:*** Automatic Python Interpreter Selection

- You can alternatively add the following line of code to your VSCode `settings.json` file so that your text editor can automatically detect any `.venv` folder in your project workspace and set it as the default Python interpreter:
  
  ```
  "python.venvPath": "${workspaceFolder}/.venv",
  ```

**5.** Activate virtual environment

  ```
  poetry shell
  ```

**6.** Install dependencies from `pyproject.toml`

  ```
  poetry install
  ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Useful resources

### Python

- [Pip](https://note.nkmk.me/en/python-pip-usage/)
- [PyPi](https://pypi.org/)
- [Poetry](https://python-poetry.org/docs/basic-usage/)

### VSCode

- [Python Environments with Visual Studio Code](https://code.visualstudio.com/docs/python/environments)

### Git

- [Git_Documentacion](https://git-scm.com/docs)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
