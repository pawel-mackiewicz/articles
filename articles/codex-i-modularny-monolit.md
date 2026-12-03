# Jak Codex spojrzał na architekturę z lotu ptaka

[Paweł Mackiewicz](https://www.linkedin.com/in/pawel-mackiewicz/)

![Człowiek i agent oglądają z góry miniaturowy model aplikacji z czterema wydzielonymi modułami.](../assets/codex-modular-monolith/hero-birds-eye.png)

Na co dzień pracuję nad agentem, który ma zarządzać obsługą klientów i wizyt w salonie masażu. CRM już działa, a od kilku tygodni dokładamy do niego warstwę agentową. Ostatnio pracowałem nad kolejnym krokiem w stronę samodzielności agenta: workerem, który miał uruchamiać jego pętlę, żeby odpowiadać na wiadomości klientów i prowadzić proces umawiania wizyt.

Z Codexem dyskutowaliśmy, czy taki worker powinien działać jako osobny proces, czy być częścią obecnej aplikacji. I przy tej okazji zacząłem patrzeć szerzej na to, jak mamy poukładany kod.

## Osobny proces czy osobny moduł

Mam sporą niechęć do dokładania procesów, jeżeli poszczególne części systemu muszą ze sobą ściśle współpracować i wspólnie realizować use case’y. W takim przypadku wolę zacząć od wyraźnego podziału odpowiedzialności i API, przez które moduły będą się komunikować wewnątrz jednej aplikacji.

Przypomniałem sobie więc o modularnym monolicie.

Mieliśmy już podział heksagonalny, ale kod był zorganizowany głównie według warstw technicznych. W miarę dokładania kolejnych funkcji w tych samych miejscach zaczęły się spotykać odpowiedzialności związane z kalendarzem, komunikacją i pracą agenta. Samo tworzenie wizyty obrastało obsługą propozycji, powiadomieniami i generowaniem potwierdzeń.

Planowanie workera było kolejną okazją, żeby to zauważyć. Coraz trudniej było wskazać, kto właściwie odpowiada za cały proces i gdzie powinny trafiać następne decyzje związane z automatyzacją.

W takich momentach zwykle myślę, że trzeba przyjrzeć się abstrakcjom. Kiedy kolejne zmiany wymagają coraz więcej uzgadniania między pozornie osobnymi elementami, warto jeszcze raz sprawdzić, czy dobrze podzieliliśmy odpowiedzialności.

## Właśnie po to jest tu człowiek

Moja pierwsza myśl była dosyć wygodna: to świetny przykład tego, dlaczego człowiek nadal jest potrzebny w pracy z agentem. Patrzę na codebase z lotu ptaka, widzę, że zaczynamy go niepotrzebnie komplikować, i potrafię zaproponować większą zmianę.

W [poprzednim tekście](testowanie-agenta-recepcjonisty.md) pisałem o instynkcie, który podpowiadał mi, że kolejne pomysły na testowanie agenta robią się zbyt skomplikowane. Tutaj miałem podobne poczucie. Tyle że tym razem miałem już w głowie kierunek refaktoru.

Zanim jednak uznałem to za dowód na wyjątkową rolę człowieka, chciałem sprawdzić, czy Codex potrafi zauważyć ten sam problem.

W osobnej sesji poprosiłem go o przegląd repozytorium i wskazanie okazji do refaktoru. Nie opisywałem podziału na moduły, który chodził mi po głowie.

Pierwsza odpowiedź była sensowna. Znalazł problemy w obsłudze wiadomości, wstrzykiwaniu zależności i zarządzaniu transakcjami. Było co poprawiać, ale nadal patrzył niżej, niż chciałem.

Dopisałem tylko:

> its all? nothing bigger?

I to wystarczyło 😄

## To samo repo, szersze spojrzenie

Codex przyjrzał się większym zależnościom i zaproponował podział na moduły z wyraźnymi odpowiedzialnościami:

- kalendarz — wizyty, plan pracy, blokady i dostępność,
- komunikacja — rozmowy, wiadomości i ich dostarczanie,
- obsługa rezerwacji przez agenta — uruchamianie agenta, rekomendacje, zatwierdzanie i dalsza obsługa,
- konfiguracja — informacje o salonie, persona, ustawienia modeli i przykłady rozmów.

Zauważył też, że podstawowa operacja kalendarza zaczęła zależeć od procesu obsługi rezerwacji przez agenta, a propozycja wizyty ma własny cykl życia, który warto oddzielić od zakończonego generowania odpowiedzi.

To był ten sam rodzaj problemu, który miałem w głowie.

Po kilku poprawkach z mojej strony mieliśmy plan. Najpierw ustalić granice, właścicieli odpowiedzialności i dozwolone zależności. Potem rozplątać to, co jest ze sobą pomieszane, i stopniowo wydzielać moduły. Sam refaktor jest jeszcze przed nami.

Na koniec poprosiłem Codexa, żeby z wypracowanego podejścia zrobił skilla. Teraz mogę go wywołać przy kolejnej takiej sytuacji. Jeszcze nie wiem, w którym miejscu workflow powinien uruchamiać się regularnie, więc póki co wołam go z palca.

![Agent przygotowuje wielorazową kartę przeglądu architektury obok modelu aplikacji.](../assets/codex-modular-monolith/review-to-skill.png)

## Co z tym spojrzeniem z lotu ptaka

Zaczynałem od przekonania, że właśnie znalazłem dobry przykład czegoś, do czego nadal potrzebny jest programista. Po chwili okazało się, że w tej konkretnej sytuacji wystarczyło poprosić agenta, żeby spojrzał szerzej.

Mój udział nadal był potrzebny: zauważyłem problem, zadałem dodatkowe pytanie i poprawiłem plan. Ale skoro Codex potrafił wykonać tę analizę, to mogę też zadbać o to, żeby podobny przegląd był częścią procesu. Skill jest pierwszym krokiem w tę stronę.

Coraz bardziej przekonuje mnie więc podejście, żeby szukać kolejnych fragmentów własnej pracy, które da się w ten sposób oddać agentowi. Również tych, które jeszcze chwilę wcześniej uważałem za dobry argument za naszą niezastąpionością.

Chyba warto sprawdzać, jak sprawić, żeby nasz ręczny udział był coraz mniejszy, a proces coraz bardziej samodzielny.

Jeżeli nie my to zrobimy, zrobi to ktoś inny (:

[Wszystkie artykuły](../README.md)
