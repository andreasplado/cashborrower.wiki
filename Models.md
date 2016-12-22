Models are meant to be the core of the project.<br>
If you design an idea of a app or something, you defenitely have heard of model design.<br>
You need to know something about many-to-many or one-to-many relationships with the enitites.<br>
Never design a project without making an ERD because it is kind a messy if you do so.<br>
Models are the core aspect of this djangorestframework.<br>
Any time you change model make sure you do several important things:<br>

First of all make sure you have path to python environment with a shell.
If you dont know how to add environment variables check out from the google.
go into a directory with cd or ls(dpends whether you use unix or windows operating system. If u use powershell it really doesn't matter ;) )

### Making migrations
* make migrations with specified command on terminal or powershell:
```
python.exe .\manage.py makemigrations
```
```
python.exe .\manage.py migrate
```
If this doesn't work and you are stucked and don't care about data please delete db.sqlite3 locaqted in the root of this directory.<br>


Every time you change model. make sure you migrate the project. Otherwize it wont run.<br>
Lets get to the code.<br>

### Example code of model
I'll give an example of user of this project
```
class User(models.Model):
    gmail = models.CharField(max_length=255)
    fullName = models.CharField(max_length=255)
    imagePath = models.CharField(max_length=300)
```
Model user have fields like gmail, fullname, imagePath. Make sure you define it's ax length.<br>
There are other datatypes you can use tooo eg. boolean values, datetime and so on.<br>
Its kind a sexy to see fancy datetimepicker at the admin panel ;).
