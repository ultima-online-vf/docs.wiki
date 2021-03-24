* Setup: co należy zainstalować
* Git: jak działa, co to branch i fork
* Struktura klienta i serwera: co robi klient, a co serwer i jak się komunikują, pliki wsadowe, pliki grafik, cliloc
* Stawianie i testowanie serwera lokalnie
* Jak zrobić pierwszą prostą zmianę
* Podstawy programowania obiektowego: klasy, obiekty, metody, pola, interfejsy, superklasy
* Struktura kodu ModernUO
* Koncepty w kodzie UO: Layers (Warstwy ubrań), mods, props, pakiety, akcje, animacje i inne różne różności
* jak stworzyć propozycję zmiany na github (PR)


serializacja - do edycji

* Masz jakiegoś moba albo item i przy savie musi być zapisany - a więc trzeba mu nadać kompaktową postać 'strumienia bajtów'
* innymi słowy zapisać w formie binarnej
* przy zapisie będzie uruchamiana metoda Serialize a przy wczycie Deserialize
* zawsze przy zmianach w klasie musisz upewnić się, że potrafisz nowe atrybuty serializować i deserializować
* inaczej nie będą one zapisane, co nieuchronnie prowadzi do błędów
* serializuje się tak, że wszystkie pola po kolei zamieniasz w bajty, a potem odczytując po kolej budujesz na nowo z tych bajtów obiekt uprzednio zapisany
* ostatnią wartością jaką zapisujesz jest numer wersji (chodzi o wersję klasy dla twojego obiektu)
* ostatnia wartość przy zapisie będzie pierwszą wartością przy wczytaniu - wczytuje się w odwrotnej kolejności, dlatego kolejność jest ważna i musi tak zostać zachowana
* ta wersja pozwoli twojemu kodowi wczytującemu dowiedzieć się z którą wersją klasy obiektu ma do czynienia
* jeśli zapisałeś twoją zbroję na dysku, potem dodałeś nowy atrybut, to ta zapisana wersja nie będzie miała twojego nowego atrybutu
* i dzięki wersji twój dobrze napisany kod wczytujący powinien pominąć wczytywanie twojego nowego pola i od razu wczytywać tylko stare atrybuty
* w przeciwnym razie próbowałbyś wczytać stary atrybut do nowego pola - to mogłoby skutkować błędem lub wczytaniem obiektu z innymi wartościami niż się go zapisało