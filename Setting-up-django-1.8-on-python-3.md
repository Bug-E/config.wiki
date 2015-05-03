This is a guide for people starting with python and django. Even if you're new in both, I bet it would take lesser time to setup a django server than most other mvc frameworks.

_NOTE: The guide is mainly for Ubuntu/Mac users. Although you can find your way for other linux versions. (May God help windows developers)_

* You already have python 2.7(python --version). If not just do a system upgrade(apt-get upgrade).
* You already have pip(pip --version) the python package installer. Comes with python2.7 or later.
* [Install python3](https://www.python.org/downloads/).
* Verify the installation
```
python3 --version
```
* Now you have two choices

## 1.  Making python3 your default python version
```
python --version # 2.*
which python # In my case /usr/local/bin/python
cd /usr/local/bin
sudo rm python
which python3 # /usr/local/bin/python3
sudo ln -s /usr/local/bin/python python
python --version # 3.*
```

## 2. [Recommended] Create a virtualenv for python3 and let your default python version have python2
```
pip install virtualenv
pip install virtualenvwrapper
mkdir -p ~/.vnvs
# adds the virtualenvwrapper init script to load automatically
cat >> ~/.bash_profile # (~/.bashrc on ubuntu, .bash_profile on mac)

source /usr/local/bin/virtualenvwrapper.sh
export WORKON_HOME=~/.vnvs
^C   # <ctrl> c to end input

# Open another terminal or run following to load the changes for the first time
source ~/.bash_profile # ~/.bashrc on ubuntu

# Create a virtualenv with python3
mkvirtualenv -p python3 py3
# You have successfully created a separate python environment with python3
# Notice that your terminal now has (py3) prefix. That means py3 is in effect.
# You can disable it with running `diactivate`.
python --version # 3.*
deactivate
python --version # 2.7.*
workon py3
# Any package you install via pip install (!!without sudo!!) while in this mode will be a local package.
# And any package installed in system will not be visible in the virtual environment by default (Though you can change that if you wish). Also notice ~/.venv/py3 directory. This contains all the python3 related data.
```

* Now you have python3 set-up. We need to install django now.
```
pip install django  # Note: Never run this as sudo if you're on virtual environment. For system installation a sudo is required. Hopefully django-1.8 will be installed.

# We can easily verify the installation of python packages
pip freeze | grep -i django # it is a good idea to put alias grep="grep -i" in ~/.bash_profile or ~/.bashrc
```

* Now follow the django [documentation](https://docs.djangoproject.com/en/1.8/intro/tutorial01/).