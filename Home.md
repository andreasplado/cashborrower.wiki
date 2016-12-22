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

First make Make data serializer

```
class CommentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Comment
        #fields =('comment')
        fields = '__all__'
```

Then make view. Don't forget to use pagination. It is really important for lazyloading data in my app.
You can only use Pagination class inside generics.

Example:

```
class CommentListView(generics.ListCreateAPIView):
    serializer_class = CommentSerializer
    pagination_class = StandardResultsSetPagination
    def get_queryset(self):
        post_fk = self.kwargs['post_fk']
        return Comment.objects.filter(loan=loan_fk)

Then path to url-s with foreign key.
```
Then add CommentListView inside urls. The view must use .as_view. This way you can call generics view.

```
urlpatterns = [
    url(r'^admin/', admin.site.urls),

    url(r'^loans/$', views.LoanListView.as_view()),
    url(r'^loan/(?P<id>[0-9]+)', views.LoanDetailAPIView.as_view()),
    url(r'^loan/update/(?P<id>[0-9]+)/', views.LoanUpdateAPIView.as_view()),
    url(r'^loan/delete/(?P<id>[0-9]+)', views.LoanDeleteAPIView.as_view()),

    url(r'^loancomments/loan/(?P<loan_fk>[0-9]+)', views.CommentListView.as_view()),
    url(r'^loancomment/loan/(?P<loan_fk>[0-9]+)/comment/(?P<id>[0-9]+)', views.CommentDetailAPIView.as_view()),
    url(r'^loancomment/update/loan/(?P<loan_fk>[0-9]+)/comment/(?P<id>[0-9]+)', views.CommentUpdateAPIView.as_view()),
    url(r'^loancomment/delete/loan/(?P<loan_fk>[0-9]+)/comment/(?P<id>[0-9]+)', views.CommentDeleteAPIView.as_view()),
]


```



To refresh the site use pareload in pythoneverywhere console of just click the refresh site button ;)



###How to refresh site after updates

You need to use https://github.com/ayys/pareload

###How To Use pareload

```
cd pareload
./pareload

```
You can run 
    ```
    pa-refresh
    ``` from anywhere to refresh the webapp

###Need Help?
To make user for the event handling system please contact with the repository owner andreasplado@gmail.com