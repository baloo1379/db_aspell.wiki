# flaskr:
- [\_\_init\_\_.py](#init)
- [models](#models)
- [controllers](#controllers)
- [services](#services)
- [templates](#templates)
- [static](#static)

# front
- [JS]($js)
- [SCSS](#scss)

## init
Plik w którym aplikacja rozpoczyna życie. Inicjowany tutaj jest każdy z modułów i każdą zmienna globalną np. ścieżkę do bazy danych.

## models
Moduł który tworzy połączenie z bazą oraz dostarcza modele, które można potem użyć
- \_\_init\_\_.py - injectowanie instancji flaska do modułu
- db.py - połączenie z bazą

## controllers
- \_\_init\_\_.py - injectowanie instancji flaska oraz inicjowanie Blueprinta
- index.py - przykładowy kontroler, korzysta z blueprinta

## services
- \_\_init\_\_.py - injectowanie instancji flaska oraz inicjowanie Blueprinta

## templates
- index.html

## static
- app.js - tu jest skompilowany kod js aplikacji
- app.css - tu są całe skompilowane style

## js
Tutaj będzie cały surowy kod js

## scss
Surowe style


