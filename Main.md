Welcome to the cashborrower wiki!

This is cahsborrower but the main reason is to help users understand using djangorestframework.
To run the project download it. Make sure you have python installed in your computer and python access through terminal or powershell. If you have so go into the root of your directory where project exist and run:

```
python manage.py runserver

```
This should start server. This fancy framework gives you the url where the site is located.
Go there with your web browser and voilaa.

If this doesn't work make sure you create database. Dababase is no included with this project, because of security concerns.
If you don't have database in your root directory just run the command:

```
python manage.py migrate --run-syncdb

```

This creates the database.
Now you also have to create the superuser, so you can log in into the magically created backend admin panel ;)
To create superuser you just need to type in terminal:

```
python manage.py createsuperuser

```

Then django asks several questions(your new username, your password and email)
If you entered all these successfully you can start adding and controlling data through admin panel! Easy huh! :)

###How To continue developing

1. Make model<br>
2. Make serializer
3. Make view
4. Add the view to the urls.py


###Need Help?
To make user for the event handling system please contact with the repository owner andreasplado@gmail.com