# BAIP Parser UI
BAIP Parser UI is the presentation layer for the BAIP Parser project.

## Things you should know ...
As a development team, we should endeavor to factor out all common concerns into their own Python module structure.  This, in turn, should translate to an install­able, RedHat-style RPM.  Fortunately, the BAIP Parser UI project repository structure follows a consistent workflow pattern that helps you manage your development environment with a few simple commands.

## The Python-based BAIP Git Repositories
All BAIP projects are hosted on [GitHub](https://github.com/loum)

### Cloning a Repo
The BAIP-Parser UI project is a top-level repo (a repo that actually provides project-specific functionality).  BAIP-Parser UI relies on other repos (dependency chain) that can also be cloned and modified as per these steps.  For example, BAIP-Parser UI requires [logga](https://github.com/loum/logga), [filer](https://github.com/loum/filer), [configa](https://github.com/loum/configa) and [daemoniser](https://github.com/loum/daemoniser).

To clone the BAIP-Parser UI repo to your Linux development environment, on the command line enter:

    $ git clone https://github.com/loum/baip-parser-ui.git

### Keeping your Local Project Tree Up-­to­-date
A `git clone` is a point­-in­-time representation of the upstream project repository.  As the upstream repo diverges from your `HEAD` you will want to periodically pull those changes into your own local copy:

    $ cd <proj_dir>
    $ git pull origin master

Applying the principles of [gitflow](http://nvie.com/posts/a-successful-git-branching-model/) (and we should), `master` should contain the stable, potentially releasable cut of the code base at any time. Breaking `master` is a very naughty thing to do.

All `git` caveats apply here.  Google will have more information about how to stay current and avoid conflicts etc.

## The BAIP Project UI Repository Structure
Cloning a repository as per the notes above will create a directory relative to where you launched `git clone` from.  This is the top-level project directory within your local development environment.

The top-level project directory will be referred to as `<proj_dir>` which will also include the path from where you launched `git clone` in your local environment.

The files under `<proj_dir>` include:
* Makefile
  * Standard `make­`-like behavior here.  Typical targets include:
    * `test` to drive the project test harness
    * `build` to create the RPMs for deployment
    * `docs` to build the project documentation
* `doc`
  * The raw reStructuredText­-style markup that is used to build the project documentation with Sphinx
  * `baip_parser_ui`
  * project source code directory.  This could be any token but has been set to baip_parser-ui to reflect the BAIP Parser UI project context
* `MANIFEST.in`, `README.txt`, `setup.cfg`and `setup.py` are all required by Python's `setuptools` which are required to build our RPM

From the command line:

    $ ls ­1 <proj_dir>
    doc
    Makefile
    MANIFEST.in
    baip_parser_ui
    README.txt
    setup.cfg
    setup.py

## Running the Development Server
The BAIP-Pasrser UI is built on [Flask web microframework](http://flask.pocoo.org/).  Flask provides it's own WSGI compliant web server that can be used during development.  Note that the Flask web server is not intended to be used in a production environment as a substitute for a proper web server such as Apache/Nginx.  Current, support for a production web server is not available in the BAIP Parser UI package.

To star the Flask web server, run `./run.py` from within the `<proj_dir>`:

    $ ./run.py
    ...
    2015-05-06 23:28:20,138 INFO::  * Running on http://0.0.0.0:5000/
    2015-05-06 23:28:20,147 INFO::  * Restarting with reloader

To abort the Flask web server use `Ctrl­-C`.

By default, the Flask web server will listen on port 5000.  If this conflicts with another process on the same port you can adjust the port number by editing the `run.py` file and replacing `baip_parser_ui.app.run(host='0.0.0.0', debug=True)` with `baip_parser_ui.app.run(port=<port_integer>, host='0.0.0.0', debug=True)`

## Test Driven Development (TDD) Support
Since the TDD workflow pattern requires frequent calls to the test harness, the command itself has been factored into the Makefile.  To invoke the unit test harness for the project simply run `make test` from within the <proj_dir>:

    $ cd <proj_dir>
    $ make test
    ...
    2015-05-06 22:54:06,147 INFO:: File "banana.html" has accepted extension?: True
    ok
    Allowed filename extensions: not in extension list. ... 2015-05-06 22:54:06,150 DEBUG:: File name|valid
    extensions: "banana"|['html', 'htm']
    2015-05-06 22:54:06,151 INFO:: File "banana" has accepted extension?: False
    ok
    ------------------------------------------------------------------------------
    XML: nosetests.xml
    ------------------------------------------------------------------------------
    Ran 3 tests in 0.017s
    OK

`OK` denotes successful completion of the unit tests.  `OK` is also a trigger used within the Jenkins CI tool.

## Project Documentation
To build the project documentation, use the `docs` target within the Makefile:

    $ cd <proj_dir>
    $ make docs
    PYTHONPATH=. sphinx­1.0­build ­b html doc/source doc/build
    Running Sphinx v1.0.8
    loading pickled environment... not yet created
    ...
    build succeeded.

Sphinx will create a web browse­able directory structure with content taken directly from the source code. To sample the content, you can spin up the project's simple web server and navigate to your server's IP at port 8888 using any web browser.  To start the project web server:

    $ cd <proj_dir>/doc/build
    $ ./http_server.py

The project's web server is very simple and will block your command line.  To kill the web server use `Ctrl­-C`

## RPM Package Build
Python's [setuptools](https://pypi.python.org/pypi/setuptools/12.0.5) drives the project's RPM build.  Again, this is managed via the Makefile:

    $ cd <proj_dir>
    $ make build
    ...
    moving build/bdist.linux-­x86_64/rpm/SRPMS/python­-baip-parser-ui-­0.0.1-1.src.rpm ­> dist
    moving build/bdist.linux­-x86_64/rpm/RPMS/noarch/python­-baip-parser-ui-0.0.1­-1.noarch.rpm ­> dist

A successful build will create an RPM bundle under the `<proj_dir>/dist` directory:

    $ cd <proj_dir>
    $ ls ­-1 dist
    python­-baip-parser-ui-0.0.1­-1.noarch.rpm
    python­-baip-parser-ui-0.0.1­-1.src.rpm
    python­-baip-parser-ui-0.0.1-1.tar.gz

`python­-baip-parser-ui-0.0.1­-1.noarch.rpm` is the package that should eventually be deployed to your preferred package hosting solution.