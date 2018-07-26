# Add table to inga/models.py file and migrate to database
Create new table and migrate to database following instructions in Migrations section.

# Give new table a URL
## 1. Create serializers for models in ingaapi/serializers.py
* Add new table name (the name used in inga/models.py) to the end of the comma separated list starting with `from inga.models import`.
* For each new table you created, add the 5 lines you see repeat the whole file. Generally, follow the format: 

```python
class TableSerializer(ModelSerializer):
    class Meta:
        model = Table
        fields = '__all__'
```

## 2. Create ViewSets for each new table in ingaapi/views.py 
* Add new table name(s) to import line at top of this file as in previous step. 
* Add the serializers to the line starting with `from ingaapi.serializers import`, just add each of the different TableSerializers you created in the last step (i.e. ChemistrySerializer for table named Chemistry, etc.)
* At the bottom of the file, add the viewsets. This looks like:

```python
class TableViewSet(ModelViewSet):
    queryset = Table.objects.all()
    serializer_class = TableSerializer
    filter_fiels = '__all__'
```

## 3. Register viewsets with the url router in ingaapi/urls.py
At the end of the `router.register` block of code, add a line for each new table, that reads `router.register(r'table', views.TableViewSet)`

## 4. Save changes, commit them, and push to GitHub

## 5. Restart the server
* Log onto the CHPC server (using putty as described in Migrations documentation).
* Make sure you are in a bash shell by running `bash`
* Navigate to the application directory with `cd /var/www/webapps/inga`
* Run `sudo git pull`. It will prompt for your password. You should see a message that Git is updating files. If you don't, you probably didn't correctly push your changes to GitHub -- check in a browser.
* Restart the server with `sudo systemctl restart httpd`. It should restart (you won't see any output unless something goes wrong).