# Developing FWAdmin

You are invited to contribute to the improvement of FWAdmin. Before starting, please [open a issue](https://github.com/dainok/fwadmin/issues "FWAdmin issues") in the FWAdmin repository and discuss your idea.

To begin, you need to fork the FWAdmin repository on GitHub.

Next, set up your local environment as follows:

~~~
mkdir ~/src
cd ~/src
ln -s /opt/netbox
git clone https://github.com/USERNAME/fwadmin
git checkout -b NEWBRANCH
~~~

After executing the above commands, ensure that:

* `~/src/netbox` points to your local NetBox installation.
* `~/src/fwadmin` points to your forked FWAdmin repository.

Replace the following placeholders in the script:

* USERNAME: replace with your GitHub username.
* NEWBRANCH: replace with the name of the branch you are creating.

Please note that a local NetBox configuration with the FWAdmin plugin installed is assumed. Refer to the third chapter on how to install NetBox with FWAdmin.

## Install FWAdmin from a local directory

Within the third chapter, FWAdmin is initially installed from the official PyPI repository. However, for development purposes, it is necessary to utilize a locally available version of FWAdmin.

~~~
sudo -u netbox echo "-e ${HOME}/src/fwadmin" > /opt/netbox/local_requirements.txt
sudo -u netbox /opt/netbox/upgrade.sh
~~~

To circumvent potential permission conflicts, it is advisable to reinstall NetBox using your individual user account when performing a development installation.

## Starting NetBox

During the development process, it is essential to monitor logs in real-time and frequently restart daemons. As a common practice, I am accustomed to manually initiating daemons from the command-line interface (CLI).

~~~
/opt/netbox/venv/bin/python3 manage.py runserver 0.0.0.0:8000 --insecure
/opt/netbox/venv/bin/python3 manage.py rqworker high default low
~~~

## Testing

Before committing a pull request, it is crucial to test your environment. Testing locally will save you time.

The PostgreSQL user configured in NetBox must have the privilege to create new databases:

~~~
sudo -u postgres psql
alter user netbox createdb;
~~~

Install additional prerequisites:

~~~
sudo apt install pre-commit
/opt/netbox/venv/bin/pip install pylint
~~~

Lint your code:

~~~
cd ~/src/fwadmin
pre-commit run --all-files
/opt/netbox/venv/bin/pylint --rcfile=.pylintrc fwadmin
~~~

Test your code:

~~~
/opt/netbox/venv/bin/python3 /opt/netbox/netbox/manage.py test fwadmin --keepdb
~~~

If everything is functioning correctly, you can proceed to commit your code and create a pull request.
