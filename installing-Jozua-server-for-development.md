#### This is the page for development installation. For installing Jozua for regular usage see [Installing Jozua server](installing-Jozua-server)

# Windows 10
## Install prerequisites

* Install [python3](https://www.python.org/ftp/python/3.6.6/python-3.6.6-amd64.exe)
* Install [GIT](https://git-scm.com/download/win)
* Clone the master branch using e.g. `git-bash` or your favourite git UI
  * https (recommended): `https://github.com/protospacenl/3DScanner.git`
  * ssh: `git@github.com:protospacenl/3DScanner.git` (see [here](https://gist.github.com/developius/c81f021eb5c5916013dc) for setting up git with ssh)

**Note 1:** when installing python make sure _pip_ is selected for install and the option _add python to PATH_ is checked!

**Note 2:** it is recommended to use `git-bash` (installed with git) as terminal instead of the windows command prompt. Using git-bash all bash scripts in the [utils](https://github.com/protospacenl/3DScanner/tree/master/utils) directory can be used making updating the cameras much easier. 

## Install dependencies

From the directory `host\server` run `install_dependencies.bat` or alternatively using the commandline run `pip install -r requirements` from within the `host\server` directory.


