### Background information
When working with many different Python projects, it is highly recommended to use a 1) virtual environment and 2) a package manager.
1) A virtual environment is a self-contained directory that contains a Python installation for a particular version of Python, plus a number of additional packages.
2) A package manager is a tool that automates the process of installing, upgrading, configuring, and removing packages inside a virtual environment.

There are multiple options to manage versions of python and packages, but this project uses one package and project manager, [uv](https://docs.astral.sh/uv/).

note: There's also a requirements.txt

### Pre-requisites
Find and follow instructions online for installing the following:
1. [Python](https://www.python.org/downloads/)
2. [Git](https://git-scm.com/downloads)
3. Optional: [Pycharm](https://www.jetbrains.com/pycharm/download/)

Please note that pycharm is not required to use this project. Feel free to use your favorite IDE or text editor.
To make installation as beginner-friendly as possible, we use pycharm to simplify the installation process. If you are
more familiar with installing software packages and setting up your environment, you should be able to find the parts
in these instructions to install it without pycharm.

### Installation on Mac and linux
Install uv with pipx:
1. Open a *terminal/cli* program and verify that python is installed on your computer.
NOTE: `python` is used here as the command to run python. If the following command gives an error, 
2. try using `py` or `python3` instead.
```bash
python --version
```

<img width="1280" alt="IScompinstall1" src="https://github.com/user-attachments/assets/6c3f7fc1-6cd2-43a7-a68e-02d3e6f2c589" />

2.Then run the following command to install pipx for your user:
Note: `pip` is a package manager for Python. 
If the following command gives an error, try using `py -m pip` or `python3 -m pip` instead.
```bash
pip install --user pipx"
```
3. Ensure that the pipx directory is added to PATH (more information on this [here](https://phoenixnap.com/kb/add-python-to-path)).
```bash
pipx ensurepath
```
4. Close and re-open the *terminal* for the PATH changes to take effect.
5. Install uv with pipx.
```bash
pipx install uv
```
<img width="867" alt="IScompinstall3" src="https://github.com/user-attachments/assets/30655eb8-408c-4532-bd97-ed331f6a8c2d" />

6. Check which versions of python are available to install with uv
```bash
uv python list
```
7. Install python 3.11.12 (or whatever version of python 3.11.x is available)
```bash
uv python install 3.11.12
```

##### Install the project

7. Open pycharm (must be version 2024.3.2 or later) and navigate to File --> Project from Version Control. 
8. OR if using pycharm for the first time, open the application and select "clone repository."
9. Copy/paste the github link below for the URL and choose a directory where you would like to store the project. You can install git at this stage if you have not already.
```bash
https://github.com/SiGran/OLAF.git
```
<img width="752" alt="IScompinstall7" src="https://github.com/user-attachments/assets/6e0871a4-940f-4dc8-90c2-ab57e82b2ec7" />

#### Activate the virtual environment
10. Open a  terminal in pycharm and run the following to create the virtual environment:
```bash
uv venv
```
Note: if uv is not being found:
- make sure you're using the terminal in pycharm, not the system terminal
- restart pycharm (or just the terminal in pycharm)
- make sure uv is installed correctly and available in your PATH:
```bash
pipx list | grep uv
```
- if installed, but `uv venv` is still not working: restart entire computer

<img width="1041" alt="IScompinstall8" src="https://github.com/user-attachments/assets/c122ca24-eb8d-4739-95fd-908f44ab0ee6" />

1activate the virtual environment by running the following command in the pycharm terminal:
```bash
source .venv/bin/activate
```

12. Run "uv sync" in the terminal.
```bash
uv sync
```
13. Close and re-open pycharm.

#### Select the interpreter
14. Select the interpreter at the bottom right hand corner of the application and nagivate to "add local interpreter."
15. Select "select existing" and "uv" for the type of interpreter. If pycharm did not automatically detect where uv is installed on your computer, find its location and use this for "path to uv." Set the virtual environment (uv env use) by navigating to the "python.exe" installed in the "Scripts" folder where you installed the program.

<img width="1037" alt="IScompinstall10" src="https://github.com/user-attachments/assets/9b54f8a3-5ccf-437b-9a49-d8cbab0a5935" />
