pyenv allows you to install and switch between multiple Python versions easily without interfering with the system interpreter. 
 

Install system dependencies required to build Python from source:

```
sudo apt update
sudo apt install build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python3-openssl git

```
Install pyenv: Follow the installation instructions on the [pyenv GitHub page](https://github.com/pyenv/pyenv).

```
curl -fsSL https://pyenv.run | bash
```


 A common way is using the automatic installer.
Use pyenv to install Python 3.8:

```
pyenv install 3.8
```

Set Python 3.8 as the default for your user or a specific project:
```
# Set as global default for your user
pyenv global 3.8
```
# Or set for a specific project directory

```
cd my_project_folder
pyenv local 3.8

```