Detailed documentation on migrations using django can be found [here](https://docs.djangoproject.com/en/2.0/topics/migrations/). Migrations are Django’s way of propagating changes you make to your models (adding a field, deleting a model, etc.) into your database schema.

# Make changes to inga/models.py file
This might involve:
* Adding new table to models.py file. Follow template used for existing tables. The general format is:
```python
class TableName(IngaBase):
    column_name1 = models.DataType(blank=True, null=True)
    column_name2 = models.DataType(blank=True, null=True)
```
* Adding or removing a column to a table in the database or make other structural changes.

After completing changes and saving the file, push changes to this repository.

# Connecting to the server
You should use SSH to connect to the server. On Windows, you should download [PuTTY](http://www.putty.org), and on Mac you should use Terminal. If you are using PuTTY, type `coleykursarlab.chpc.utah.edu` into the Host Name box and click "Open". It will prompt you for your username, this is your uNID. Your password is your CHPC password. 

If you are using terminal, type the command `ssh (your uNID)@coleykursarlab.chpc.utah.edu`. Your password is your CHPC password. The command should not include any parentheses, for example, `ssh u0123456@coleykursarlab.chpc.utah.edu`.

# Navigating to the correct directory
To navigate to the source directory, use the command `cd /var/www/webapps/inga`.

# Activating the virtual environment
If on a Windows computer, run the command `bash`. To activate the virtual environment, type the command `. ingaenv/bin/activate`. You should see the prefix `(ingaenv)` in front of your command prompt now. 

# Updating code and SQL
To update the code and migrate the changes, run the following commands. Commands beginning with `sudo` may prompt you to re-enter your password.
 1. `sudo git pull`
 2. `cd kursarcoley`
 3. `sudo python manage.py makemigrations`
 4. `sudo python manage.py migrate`

Sometimes after running `git pull`, you will have to approve a merge commit. You will see the text `Merge branch 'master'...` at the top of the screen. To approve, press `ESC`, type `:wq`, and hit `Enter`. Not all changes to the database are propagated through migrations. If you are making a non-structural change such as editing a custom save method for one of the models/tables, you need to restart the server: `sudo systemctl restart httpd`.

If you specified new fields as required without providing a default, you will be prompted to provide a default during the `makemigrations` step. Otherwise, congratulations, you've modified the database. 

# Restarting the application server
To restart Apache, run the command `sudo systemctl restart apache`