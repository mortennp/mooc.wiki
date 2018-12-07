# Magics
* Full [list](https://ipython.readthedocs.io/en/stable/interactive/magics.html)
* Use %debug with no args for post-mortem, with args for pre-mortem
* %pdb is automatic post-mortem %debug

# Debugging
* %pdb
* %debug
* [PixieDust](https://pixiedust.github.io/pixiedust/use.html) debugger

# Env
* import sys
* !conda install --yes --prefix {sys.prefix} <package>
* !{sys.executable} -m pip install –upgrade-strategy only-if-needed <package>

* If package does not exist in conda, use conda build to create a conda packaging of it (conda skeleton command for PyPi packages).
* Alternatively, if degrading to using conda and pip both, first use conda for as many packages as possible, and then pip for rest. In case it later becomes necessary to install another package that exists on conda, create a new env, and start over.
* Keeping package requirements in a separate requirements.txt for use with conda env command facilitates starting over often.

* Use pip only after conda
  * install as many requirements as possible with conda, then use pip
  * pip should be run with –upgrade-strategy only-if-needed (the default)
  * Do use pip with the –user argument, avoid all “users” installs

* Use conda environments for isolation
  * create a conda environment to isolate any changes pip makes
  * environments take up little space thanks to hard links
  * care should be taken to avoid running pip in the “root” environment

* Recreate the environment if changes are needed
  * once pip has been used conda will be unaware of the changes
  * to install additional conda packages it is best to recreate the environment

* Store conda and pip requirements in text files
  * package requirements can be passed to conda via the –file argument
  * pip accepts a list of Python packages with -r or –requirements
  * conda env will export or create environments based on a file with conda and pip requirements

* [Blog](https://www.anaconda.com/blog/developer-blog/using-pip-in-a-conda-environment/)
