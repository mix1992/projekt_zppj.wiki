# Projekt aplikacji radia internetowego dla radiowęzłów.

Celem projektu jest stworzenie aplikacji webowej, służącej do sterowania radiowęzłem za pomocą serwisu webowego. Aplikacja może zostać zastosowana w szkołach, firmach i placówkach gdzie puszczana jest muzyka z wykorzystaniem radiowęzła. Ułatwi ona zarządzanie uruchamianymi stacjami radia poprzez stronę internetową.

Autoryzacja użytkowników będzie odbywała się przy użyciu tokena REST-owego. Użytkownik po zalogowaniu będzie mógł uruchamiać stacje radia internetowego lub zatrzymywać działanie radia internetowego. Dodatkowo będzie mógł dodawać nowych użytkowników którzy będą mogli się zalogować i zarządzać radiem oraz dodawać "ulubione" stacje radia internetowego.

Odtwarzanie radiostacji internetowych będzie wykonywane poprzez aplikacje konsolową cvlc (jeden z pakietów odtwarzacza VLC), sterowanie aplikacją będzie polegało na uruchamianiu poleceń bashowych z poziomu Javy. Backend aplikacji będzie wykonany w Javie EE z wykorzystaniem endpointów REST-owych, bazy danych postgreSQL w celu przechowywania danych użytkowników i "ulubionych" stacji internetowych. Front aplikacji zostanie wykonany przy użyciu JavaScript i Bootstrap. 

Do wykonania i testowania aplikacji zostanie użyty serwer Wildfly uruchomiony na systemie Linux.
