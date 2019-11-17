### Pomoc w używaniu issues i pull request
[github/hub](https://github.com/github/hub)
oficjalne rozszerzenie do konsoli wspierające wiele funkcji GitHuba.

Po instalacji można używać w konsoli polecenia `hub` zamiast `git`

Pożądana przeze mnie funkcjonalność, to zamiana Issues na Pull Request, co zapobiega duplikowaniu zadań w tablicy.

W momencie, kiedy **ukończycie** pracę nad problemem i chcecie zrobić merge request, zróbcie z poziomu konsoli

        hub pull-request -i <githubowy numer issue>

gdzie ten githubowy numer issue, to numer z kratką znajdujący się za nazwą issue np [#4](#4)

### PyCharm x WSL i `unresolved reference`
Projekt wymaga korzystania z pythona zainstalowanego na linuxie. PyCharm ma wbudowane API komunikacji z WSL i pyrhonem na nim się znajdującym, lecz moze występować irytujący błąd w postaci nie rozpoznawanie przez IDE zainstalowanych modułów, co powoduje wyrzucanie błędów typu `unresolved reference`.

Rozwiązaniem jest zainstalowanie na WSL paczki `rsync`

        sudo apt-get install rsync
