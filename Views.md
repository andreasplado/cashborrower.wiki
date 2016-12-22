Views do all the magic for you.<br>
Querysets and Serialisers needs to be included in djangorestframework views.<br>
Views help to make **CRUD** operations to the database.<br>
There are several different choises for you to make CRUD.<br>
You can also restrict access to the viewsets with **permission_classes** field<br><br>

Viewset can have these primary required fields:
* queryset
* serializer_class
* pagination_class
* permission_classes
* lookup_field

## Queryset
Queryset is a set of query that request a data from a database or from the database file.
This project is using SQLite querys for the queryset.<br>
Queryset example with filtering boolean value:<br>
```
MyModel.objects.filter(modelfieldboolean=False).order_by('-id')
```

## Serializer class
Serializer class is a class that serializes the data for the view. At the moment it serializes the data to JSON format. You can give it whatever format you want to.

## Pagination class
Pagination class is intended to be for the pagination.
```
from rest_framework.pagination import(
    PageNumberPagination
)
class StandardResultsSetPagination(PageNumberPagination):
    page_size = 10 
    page_size_query_param = 'page_size'
    max_page_size = 1000
```

## Permission classes
Permission classes gives ability to give ability to access the requested endpoint for specified users.<br>

Shortly it comes handy if you know the basic CRUD methods: GET, POST, PUT<br>
Now brace yourslves with the generics CRUD views. Please pay attention to th class signature because it is important how you define clas in python (ListAPIView, CreateAPIView and so on).

## Lookup field
It needs to lookup for the defined field. It is used for updating data.

## READ example
READ is used for retrieving data. In most cases it is GET request
```
class MyListView(generics.ListAPIView):
    queryset = MyModel.objects.order_by('-id')
    serializer_class = my_model_serializers.MyModelSerializer
    pagination_class = StandardResultsSetPagination
    permission_classes = (permissions.AllowAny,)
```

## WRITE example
WRITE is used for posting data. In most cases it is POST request
```
class MyAddAPIView(generics.CreateAPIView):
    queryset = MyModel.objects.filter(isLoanPrivate=False).order_by('-id')
    serializer_class = my_model_serializers.MyModelSerializer
    pagination_class = StandardResultsSetPagination
```

## UPDATE example
UPDATE is used for updating data. In most cases it is PUT request
```
class MyAddAPIView(generics.CreateAPIView):
    queryset = MyModel.objects.order_by('-id')
    serializer_class = my_model_serializers.MyModelSerializer
    pagination_class = StandardResultsSetPagination
```

## UPDATE example
UPDATE is used for updating data. In most cases it is PUT request
```
class MyUpdateAPIView(generics.UpdateAPIView):
    queryset = MyModel.objects.order_by('-id')
    serializer_class = public_loan_serializers.LoanSerializer
    lookup_field = 'id'
```