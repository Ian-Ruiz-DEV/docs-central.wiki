<a name="readme-top"></a>

# 📁 Introduction

This practical guide will show you how to install and use **[Poetry (Dependency Manager)](https://python-poetry.org/)** easily and how to make sure your environment is set up correctly.

## Table of Contents

- [Poetry](#poetry)
  - [Requirements](#requirements)
  - [Installation steps](#installation-steps)
  - [Validate software installation](#validate-software-installation)
- [Running the Project](#running-the-project)
- [Useful resources](#useful-resources)
  - [Python](#python)
  - [VSCode](#vscode)
  - [Git](#git)
- [Feedback area](#feedback-area)

## Poetry

Tool for dependency management and packaging in Python. It allows you to declare the libraries your project depends on and manages (installs and updates) them automatically. Poetry provides a lock file to ensure repeatable installations and compiles your project for distribution.

### Requirements

- 📦 VSCode ([official installation](https://code.visualstudio.com/docs/setup/setup-overview))
- 📦 Python 3.9 or higher ([official installation](https://www.python.org/downloads/))
- 📦 Pip ([official installation](https://pip.pypa.io/en/stable/installation/))
- 📦 Poetry ([official installation](https://python-poetry.org/docs/#installation))

<p align="right"><a href="#readme-top">back to top</a></p>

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

<p align="right"><a href="#readme-top">back to top</a></p>

## Validate software installation

**1.** Clone the repo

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
    
![command_palette](https://github.com/user-attachments/assets/aa6d9b4c-91d7-4c19-baa6-d0eb0634cd92)

- Then type **"Python: Select Interpreter"** and press enter:

![select_interpreter](https://github.com/user-attachments/assets/a438fb7c-c9f4-49ae-9320-bf5696da3c08)
  
- Finally in the dropdown, choose the Python interpreter that has the name `('.venv': Poetry)` and you are done

![choose_interpreter](https://github.com/user-attachments/assets/7c78fba0-6a77-4bc9-917c-b95b5c3a95e9)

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

<p align="right"><a href="#readme-top">back to top</a></p>

## Useful resources

### Python

- [Pip](https://note.nkmk.me/en/python-pip-usage/)
- [PyPi](https://pypi.org/)
- [Poetry](https://python-poetry.org/docs/basic-usage/)

### VSCode

- [Python Environments with Visual Studio Code](https://code.visualstudio.com/docs/python/environments)

### Git

- [Git_Documentacion](https://git-scm.com/docs)

<p align="right"><a href="#top">back to top</a></p>

## Feedback area

If you have any comments on the documentation you just read and want me to add or update some information, let me know with a [new issue](https://github.com/Ian-Ruiz-DEV/docs-central/issues). Use the documentation template and fill in with the requested information, I will work on it ASAP!

Best regards.

***Ian Alexander Ruiz González*** - _QA Automation Tester_

<p align="right"><a href="#top">back to top</a></p>

