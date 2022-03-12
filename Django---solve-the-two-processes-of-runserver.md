When you use python manage.py runserver Django start two processes, one for the actual development server and other to reload your application when the code change.

Solution 1:
```
python manage.py runserver --noreload
```
Solution 2:
In apps.py
```
from django.apps import AppConfig
import os

class MainappConfig(AppConfig):
    name = 'mainapp'

    def ready(self):
        if os.environ.get('RUN_MAIN', None) != 'true':
             default_app_config = 'mydjangoapp.apps.MydjangoappConfig'