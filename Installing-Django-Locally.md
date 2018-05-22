# Prerequisites
These installation instructions assume that you already have the following software installed on your computer. If you don't, here is a guide for [Mac OS X](https://jason.pureconcepts.net/2016/09/install-apache-php-mysql-mac-os-x-sierra/).

 - MySQL
 - Apache
 - phpMyAdmin
 - Python

In CHPC's phpMyAdmin, click the `newinga` database and then the "Export" tab. Click the "Custom - display all possible options" button, then scroll down to the "Object Creation Options" section. Check "Add `CREATE DATABASE / USE` statement " box. Finally, press "Go" at the bottom to download the result. 

In your local version of phpMyAdmin, press "Import" on the top, and import the resulting file. You should now have a local copy of the database.

Next, clone the Git repository. Open a terminal and type the command `git clone https://github.com/zachzundel/inga` in the directory you'd like to place the code. Enter the directory once you've cloned it.

The last group of steps involve setting up the Python environment. From the command line, type `pip install virtualenv`, and then `virtualenv --python=$(which python3) venv` to create a sandboxed Python environment. Then, to enter the sandbox, type `source venv/bin/activate`. You should see the text `(venv)` appear before your prompt -- this means you are in the sandboxed Python environment. Type `pip install -r requirements.txt`, and you should see some messaging indicating that the installs have completed successfully. Once that's happened, change into the `kursarcoley` directory (`cd kursarcoley`) and type `python manage.py runserver`. You should then be able to navigate to [localhost:8000](http://localhost:8000) in your browser and see a Django page. This should behave the same as the CHPC version, with the same endpoints available to you. 