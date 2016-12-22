Urls define the endpoints and the urls for specified view.<br>
Url parameters are made up from regular expressions.<br>
Learn regular expressions : http://regexr.com/<br>
This project urls are at noortemaja/noortemaja/urls.py<br>

```
from django.contrib import admin
from rest_framework.authtoken import views
from rest_framework.urlpatterns import format_suffix_patterns

from django.conf.urls import url

from cashborrower.views import user_views

admin.autodiscover()
urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^users/', user_views.UserListView.as_view()),
    url(r'^user/(?P<id>[0-9]+)', user_views.UserDetailAPIView.as_view()),
    ...
]
```
