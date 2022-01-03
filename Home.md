# Welcome to the **CryptoExchange** wiki!


**Table of Contents**

[Django](https://github.com/endk17/cryptoexchange/wiki#django)

[Home Page](https://github.com/endk17/cryptoexchange/wiki#home-page)

[Coinbase](https://github.com/endk17/cryptoexchange/wiki#Coinbase)



## Django


- The application should be registered in [settings.py](https://github.com/endk17/cryptoexchange/blob/471a273cc41578ade108e7bb7500056171fb70ed/app/core/settings.py#L41-L49)

```python
# core/settings.py

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'payments.apps.PaymentsConfig'
]
```

- A functional view called ``home_view`` was is added to [views.py](https://github.com/endk17/cryptoexchange/blob/471a273cc41578ade108e7bb7500056171fb70ed/app/payments/views.py#L16-L38)

```python
# payments/views.py

from django.shortcuts import render

def home_view(request):
    return render(request, 'home.html', {})
```

- Create a file inside the payments app named [urls.py](https://github.com/endk17/cryptoexchange/blob/471a273cc41578ade108e7bb7500056171fb70ed/app/payments/urls.py)

```python
# payments/urls.py

from django.urls import path

from . import views

urlpatterns = [
    path('', views.home_view, name='payments-home'),
]
```

- The project-level URLs [file](https://github.com/endk17/cryptoexchange/blob/471a273cc41578ade108e7bb7500056171fb70ed/app/core/urls.py#L20) with the payments app should also be updated

```python
# core/urls.py

from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('', include('payments.urls')),
    path('admin/', admin.site.urls)
]
```



## Home Page

## Coinbase