# Connecting to the server
You should use SSH to connect to the server. On Windows, you should download [PuTTY](http://www.putty.org), and on Mac you should use Terminal. If you are using PuTTY, type `coleykursarlab.chpc.utah.edu` into the Host Name box and click "Open". It will prompt you for your username, this is your uNID. Your password is your CHPC password. 

If you are using terminal, type the command `ssh (your uNID)@coleykursarlab.chpc.utah.edu`. Your password is your CHPC password. The command should not include any parentheses, for example, `ssh u0123456@coleykursarlab.chpc.utah.edu`.

# Navigating to the correct directory
To navigate to the source directory, use the command `cd /var/www/webapps/inga`.

# Activating the virtual environment
If on a Windows computer, run the command `bash`. To activate the virtual environment, type the command `. ingaenv/bin/activate`. You should see the prefix `(ingaenv)` in front of your command prompt now. 

# Updating code and SQL
To update the code and migrate the data, run the following commands:
 1. `git pull`
 2. `cd kursarcoley`
 3. `python manage.py makemigrations`
 4. `python manage.py migrate`

Sometimes after running `git pull`, you will have to approve a merge commit. You will see the text `Merge branch 'master'...` at the top of the screen. To approve, press `ESC`, type `:wq`, and hit `Enter`.

If you specified new fields as required without providing a default, you will be prompted to provide a default during the `makemigrations` step. Otherwise, congratulations, you've modified the database. 

# Restarting the application server
To restart Apache, run the command `sudo systemctl restart apache`