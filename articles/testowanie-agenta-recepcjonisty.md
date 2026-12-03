# Od „napisz odpowiedź” do „umów wizytę”. Jak testować takiego agenta?

[Paweł Mackiewicz](https://www.linkedin.com/in/pawel-mackiewicz/)

![Dwie miniaturowe recepcje salonu, PROD i TEST, zbudowane według jednego projektu.](../assets/booking-agent-testing/hero-prod-test.png)

Od prawie roku pracuję nad CRM dla salonów masażu z integracjami AI. System siedzi już tak głęboko w codziennej pracy salonu — cała komunikacja pomiędzy klientem, salonem i pracownikami odbywa się za jego pomocą — że postanowiliśmy zmienić podejście do AI. Z pomocnika do generowania wiadomości robimy agenta odpowiedzialnego za cały proces umawiania klientów i obsługę wizyt.

Ten tekst jest o tym, jak zorganizowaliśmy testowanie takiego agenta — od SMS-ów z numeru testowego do miejsca, w którym możemy swobodnie przećwiczyć cały proces obsługi wizyty, bez mieszania danych testowych z prawdziwymi i powiadamiania pracowników. Po drodze kilka razy zmienialiśmy podejście, bo coś, co wystarczało do sprawdzania odpowiedzi agenta, zaczęło obrastać wyjątkami, kiedy chcieliśmy testować również jego działania.

Wcześniej powierzanie agentowi całego procesu nie miało według mnie racji bytu. Uważam, że agentów warto wprowadzać do procesów, które już odpowiednio poznaliśmy. Tutaj mieliśmy za sobą prawie rok pracy nad systemem i sporo okazji, żeby zobaczyć, jak salon faktycznie działa.

Pierwsza zmiana: dodajemy framework do pracy agentowej. Wcześniej był to po prostu prompt wysyłany do LLM, z zasadami działania salonu, który odpowiadał treścią wiadomości dla klienta. Teraz mamy agenta postawionego na Pydantic AI, który sprawdza terminy wizyt w systemie, używając tooli, generuje wiadomości, znając język i reguły pracy salonu, oraz przekazuje sprawę do człowieka, jeżeli coś wykracza poza jego możliwości.

Przy takim flow mamy już sporo scenariuszy, które chcemy sprawdzać na danych i zasadach działania salonu pilotażowego. Innymi słowy: pisać do agenta jako nowy albo stały klient, poprawiać instrukcje i patrzeć, jak zmieniają się jego odpowiedzi.

## Od SMS-ów do testowego chatu

Początkowo takie testy prowadziliśmy przez SMS wysyłany z numeru testowego na środowisku testowym. Dało się, ale było to niewygodne. Trudno swobodnie zaczynać kolejne scenariusze i zmieniać kontekst klienta. Do tego trzeba było stawiać całe środowisko, łącznie z podłączaniem się pod bramki SMS.

Chcieliśmy móc wejść do CRM-u i po prostu pogadać z agentem jako klient.

Pomysł był prosty: chat testowy, w którym system dla każdej konwersacji tworzy testowego klienta. Dane żyły obok prawdziwych danych biznesowych, a zwykłe widoki odfiltrowywały klientów testowych po numerach telefonu zaczynających się od 000.

Działało to dobrze, dopóki testowaliśmy głównie rozmowę i odczyty. Jednak skoro agent ma odpowiadać za cały proces obsługi wizyty, to docelowo musi również tworzyć, potwierdzać, edytować i anulować spotkania.

I tutaj testowy klient przestaje wystarczać. Testowa rozmowa zaczyna oznaczać również wizytę w kalendarzu, zajęty termin i powiadomienie pracownika.

Stanęliśmy więc przed wyborem: dokładamy kolejne dane testowe obok prawdziwych i pilnujemy następnych wykluczeń w kodzie, czy szukamy nowej drogi?

## Osobne endpointy i repozytoria

Po niedługiej rozkminie pojawił się pomysł osobnych endpointów dla testu. Logikę biznesową sharujemy z prodem, ale wstrzykujemy inne repozytoria, które zapisują dane do osobnych tabel.

Mogliśmy to zrobić dosyć łatwo, ponieważ od początku trzymamy podział heksagonalny w codebase. Nasze use case’y dostają repozytoria i serwisy przez Dependency Injection, więc możemy podmienić sposób zapisu danych albo wysyłania powiadomień.

Tylko co z odczytami dla frontendu? Co z dostępnością terminów? Co z powiadomieniami do pracowników? Przecież nie będziemy im wysyłać informacji o testowych wizytach ;)

Zaczynało się robić sporo dodatkowej obsługi. Przy każdej nowej funkcji trzeba byłoby pamiętać, jak podłączyć ją również do testowego flow. Wspólna logika biznesowa pomagała, ale nadal rozbudowywaliśmy osobną ścieżkę przez aplikację.

Dałem temu pomysłowi kilka chwil, żeby nabrał mocy, bo czułem, że jest tu jakieś rozwiązanie, którego jeszcze nie widzę. Coś… eleganckiego.

Wypiłem kawę, zjadłem ciastko i nagle mnie olśniło 😄

![Trzy etapy testowania agenta: SMS na telefonie, chat na laptopie i pełna recepcja z kalendarzem wizyt w przezroczystej obudowie TEST.](../assets/booking-agent-testing/testing-journey.png)

## Ta sama aplikacja, uruchomiona drugi raz

Po co budować osobną obsługę testowego środowiska wewnątrz aplikacji, skoro możemy uruchomić tę samą aplikację drugi raz?

Z osobną bazą danych i symulowaną wysyłką wiadomości oraz powiadomień.

W tym momencie wcześniejsze decyzje architektoniczne bardzo nam pomogły. Logika obsługi wizyt była już oddzielona od zapisu danych i komunikacji z zewnętrznymi systemami. Mogliśmy zachować te same use case’y, repozytoria, odczyty i zwykłe endpointy. Repozytoria i odczyty dostały po prostu połączenie z inną bazą, a serwisy odpowiedzialne za wysyłkę — testowe adaptery.

Wybór tych zależności przenieśliśmy na moment uruchomienia aplikacji.

Dzięki temu w teście tworzymy zwykłych klientów i zwykłe wizyty. Możemy oglądać je na tych samych ekranach i sprawdzać ten sam proces. Nie musimy dopisywać kolejnych filtrów, żeby testowa wizyta nie pojawiła się w prawdziwym kalendarzu — jest w innej bazie.

## Testowanie z poziomu CRM-u

Backend uruchamiamy z `APP_MODE=test`, a we wspólnym frontendzie przełączamy się między prodem a testem jednym przyciskiem. Test dodaje kilka przydatnych funkcji:

- wysyłanie wiadomości jako klient,
- rozpoczynanie nowych scenariuszy,
- kopiowanie rozmowy do wybranego momentu.

Do tego dochodzi integracja z produkcją, która bardzo ułatwia codzienną pracę.

Możemy skopiować aktualne ustawienia salonu z proda, zmienić instrukcje agenta i od razu sprawdzić je w rozmowie jako klient. Zobaczyć odpowiedź, przejrzeć kalendarz, poprawić ustawienia i spróbować jeszcze raz. Kiedy jesteśmy zadowoleni z efektu, możemy przenieść sprawdzone ustawienia na produkcję.

Kopiowanie odbywa się na żądanie. Test ma własne ustawienia, więc eksperymentowanie z promptem czy zasadami salonu nie zmienia zachowania agenta na prodzie.

Dla nas właśnie to sprawia, że jest to wygodne narzędzie do rozwijania agenta: wszystko mamy pod ręką, w tym samym interfejsie, z możliwością szybkiego sprawdzenia pomysłu na aktualnych ustawieniach salonu.

## Koszt i dalszy rozwój

Oczywiście jest koszt. Utrzymujemy dwie instancje aplikacji i dwie bazy. Trzeba pilnować migracji, konfiguracji i wersji kodu. Nowa integracja zewnętrzna może też wymagać przygotowania adaptera testowego.

Za to samą logikę nowej funkcji implementujemy raz. Gdy obie instancje działają na tej samej wersji kodu, możemy przećwiczyć ją w teście na osobnych klientach, rozmowach i wizytach.

Z tak przygotowanym środowiskiem dodawanie kolejnych tooli dla naszego agenta-recepcjonisty jest dużo przyjemniejsze. Bez dokładania wyjątków dla testowych rekordów i bez niewygodnej komunikacji przez SMS.

## Jeszcze jedna obserwacja

Co ciekawe, Codex z podobnym entuzjazmem podchodził do wszystkich trzech pomysłów: kolejnych wykluczeń, osobnych endpointów i repozytoriów oraz finalnego rozwiązania. Każdy potrafił uzasadnić i był gotowy wdrażać.

Przy dwóch pierwszych ciągle jednak coś mi nie pasowało. Nie miałem jeszcze lepszego pomysłu, ale instynkt podpowiadał, że niepotrzebnie to komplikujemy. Sam entuzjazm agenta nie wystarczył, żeby pozbyć się tego poczucia.

Tym razem warto było się przy nim zatrzymać. Ale o tym, jak nie stracić instynktu, kiedy agent przekonująco uzasadnia kolejne pomysły, można napisać osobny artykuł.

[Wszystkie artykuły](../README.md)
