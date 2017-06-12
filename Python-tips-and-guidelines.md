While `CogComp-NLPy` should in principle work with all the python versions, we prefer python version 3.x, but we still have and support code that uses python 2.7.

If you need Python 3, you can either use `brew`, or download and run an installer from [the Python page](https://www.python.org/downloads/).

## Code formatting

### yapf

The code formatting tool [yapf](https://github.com/google/yapf) provides reasonable defaults for code formatting and plenty of knobs to tweak formatting rules for your project. Using it will make your code look consistent, and avoid arguments about formatting in code reviews.

## Static code checks

### pylint

Using `pylint` to analyze your code and report irregularities is strongly encouraged. 

Within a virtualenv or for python 2:

  ``` bash
  pip install pylint
  ```

For python 3 without virtualenv:

  ``` bash
  pip3 install pylint
  ```

To use:
 
  ``` bash
  pylint path/to/python/code/script.py
  ```

The warnings can get irritating, so you'll want to learn how to disable some of them in code or in the pylint.rc file. Try searching the relevant github repo for "pylint: disable" to see which warnings are currently considered uninteresting. See https://pylint.readthedocs.io/en/latest/user_guide/message-control.html for more information. 


### mypy

The `mypy` tool is an experimental static type checker. It requires python 3.

  ``` bash
  pip3 install mypy-lang
  ```

To use:
 
  ``` bash
  mypy path/to/python/code/script.py
  ```


## Environment management with virtualenv

One way to set up your python development environment on OS X is to use `virtualenv`. This allows you to have separate installations of python packages for various development scenarios and to develop using both python 2 and python 3 as needed.

Basic pattern: Use `brew` to install python. Use the `pip` installed by brew to install python packages that should be globally available. Use `pip` within a virtualenv to install python packages within that virtualenv.

1. Install python and virtualenv:

  ``` bash
  brew install python
  brew install python3
  pip install virtualenv
  ```

  Q: Why install python 2 when it comes bundled with the os?  
  A: It is simple to keep the version you install up to date with brew. Also, apparently Apple has made their own changes to the bundled python, so you really don't want to rely on it to behave like python on other systems. Also apparently, upgrading OS X can mess up the bundled python.

2. To prevent you from accidentally installing a python package outside of a `virtualenv` unless you really mean to, update your `~/.bashrc` with the following lines:

  ``` bash
  # Only install python packages in virtualenv
  export PIP_REQUIRE_VIRTUALENV=true

  # Unless you really want to install python package globally
  gpip(){
     PIP_REQUIRE_VIRTUALENV="" pip "$@"
  }
  ```

3. Reload to get the updates:

  ``` bash
  source ~/.bash_profile
  ```

4. Create a directory for your virtual environments. Create this directory as a peer of your development workspace, e.g. your 'git' or 'projects' directory. The rest of this document will assume that your project directory is ~/git and your virtual environment directory is ~/venvs.

  ``` bash
  mkdir ~/venvs
  ```

5. Create and activate some virtual environments to understand how it works:

  To create and activate a python 2.7 `virtualenv` named `py2-scripts`:

  ``` bash
  cd ~/venvs
  virtualenv --prompt py2-scripts- py2-scripts
  source ~/venvs/py2-scripts/bin/activate
  ```

  To create and activate a python 3 virtualenv named `py3-proj`:

  ``` bash
  cd ~/venvs
  virtualenv --python python3 --prompt py3-proj- py3-proj
  source ~/venvs/py3-proj/bin/activate
  ```

  To leave an active `virtualenv`:

  ``` bash
  deactivate
  ```

### Optional steps to make life better

1. Install `virtualenvwrapper`. Be sure to run this command outside of any `virtualenv`:

  ``` bash
  deactivate
  gpip install virtualenvwrapper
  ```

2. Add the following lines to your `~/.bashrc`:

  ``` bash
  # virtualenvwrapper
  export WORKON_HOME=$HOME/venvs
  export PROJECT_HOME=$HOME/git
  source /usr/local/bin/virtualenvwrapper.sh
  ```

3. Reload `~/.bashrc`:

  ``` bash
  source ~/.bashrc
  ```

4. List your `virtualenvs`:

  ``` bash
  workon
  ```

5. Activate an existing `virtualenv` and associate a project directory with it. Assuming that your project directory for the `py2-scripts` `virtualenv` is `~/git/some-old-scripts`:

  ``` bash
  workon py2-scripts
  cd ~/git/some-old-scripts
  setvirtualenvproject
  ```

  Now, when you `workon py2-scripts`, your shell will automatically change to your project directory.

6. Associate a project directory with your other `virtualenv`:

  ``` bash
  deactivate
  setvirtualenvproject ~/venvs/py3-proj ~/git/new-cool-project
  ```

7. Going forward, you can create a `virtualenv` and a project directory with the same name at the same time:

  ``` bash
  mkproject [virtualenv opts] myproject
  ```

  Or create a `virtualenv` for an existing project:

  ``` bash
  mkproject -f [virtualenv opts] myproject
  ```


### Resources
 - https://hackercodex.com/guide/python-development-environment-on-mac-osx/  
 - http://virtualenvwrapper.readthedocs.io/en/latest/index.html  

