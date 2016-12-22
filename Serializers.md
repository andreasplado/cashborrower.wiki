Serializers are ment to serialize data to json.
It can be done in several different ways

```
from rest_framework import serializers
from ..models import MyModel

class MySerializer(serializers.ModelSerializer):
    class Meta:
        model = MyModel
        #fields =('model_field') #returns specified model field called 'model_field'
        fields = '__all__' #returns all fields from MyModel
```

This class serializes model 'MyModel' data.