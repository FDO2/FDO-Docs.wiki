# Futrzasty Identyfikator Dowodów Osobistych - Administratorzy

Witaj 👋

W tym miejscu znajdziesz dokładne instrukcje używania aplikacji FiDO z poziomu Administratora. 

## Czym jest FiDO?

Identyfikator FDO jest to paszport pozwalający wybranym użytkownikom na przejście weryfikacji bez potrzeby pisania odpowiedzi na pytania weryfikacyjne.

## Uzyskiwanie dostępu

Warunkiem uzyskania do systemu, jest pomyślnie zawiązanie współpracy z programem FDO. W tym celu należy skontaktować się jednym z członków zarządu, wymienionych na końcu tej strony.

## Konfiguracja aplikacji

Aby uczestniczyć w programie, należy dodać na serwer partnerski, naszą aplikację FDO.

### Dlaczego?
Ponieważ ta aplikacja, zawiera funkcjonalność do przyjmowania wniosków do systemu FDO od nowych użytkowników, oraz zawiera system automatycznej weryfikacji członków programu FDO.

## Dodanie aplikacji
Aby dodać aplikację, użyj linku przekazanego przez Zarząd FDO. 

WAŻNE! -> Aplikacji musi zostać dodana przez osobę posiadającą uprawnienia Administratora, ponieważ wszystkie uprawnienia które wymaga aplikacja przy dodaniu, są konieczne do prawidłowego działania aplikacji.

### Po wejściu w link z poziomu aplikacji, powinien się ukazać następujący ekran:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/ba87dcb9-24ea-439e-b99c-d4c99c45be2a)

### Z listy poniżej wybierz serwer partnerski i kliknij "Kontynuuj":

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/ca0a1642-2dcb-4277-b6c8-1ff4b5cc2d1b)

### Upewnij się, że wszystkie uprawnienia są zaznaczone na niebiesko, tak jak poniżej:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/6a31bb6e-8b8d-4e7d-865f-3a562e6675e0)


### Zjedź na sam dół i kliknij "Autoryzuj":

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/7b42292e-68fb-46ba-a900-6e845b004cb4)

### Poprawne dodanie aplikacji, zostanie potwierdzone takim bądź podobnym komunikatem:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/0c605243-f4c6-42a7-b92b-8fee2185f0c0)

Gotowe :) Aplikacja została dodana na serwer i jest gotowa do dalszej konfiguracji

## Konfiguracja systemu wniosków

Aby móc używać systemu wniosków, należy skonfigurować kanały oraz role odpowiedzialne za działanie systemu.
Będziemy potrzebowali 3 kanałów:
- kanał do wysyłania wniosków do sprawdzenia
- kanał do dziennika zdarzeń
- kanał dla użytkowników do składania wniosków.

### Zmiana ustawień 

Aby zmienić ustawienia należy użyć polecenia /setup channel bądź /setup role.

## Zmiana roli weryfikatorów i zweryfikowanych

Weryfikatorzy to osoby, sprawdzające wnioski do programu FDO i przesyłające dalej do sprawdzenia przez zarząd. Oto jak je ustawić:

### Wpisz polecenie /setup role w okno czatu i wybierz następującą opcję:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/829c8322-88c4-4e12-92d0-fab1ba2ef60b)

### Z dostępnych opcji wybierz "Rola Ticketów":

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/7ec1bd70-fb72-4b63-b532-952999581dba)

### Następnie wybierz opcję "value:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/857862af-f881-4527-92e6-9c55249e6c4f)


### I wybierz rolę odpowiadającą weryfikatorom, będzie ona potrzeba tym osobom, aby móc sprawdzać wnioski:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/54821c24-b9d0-4e7b-8e9e-8044aa88571e)

### Jeżeli po wprowadzeniu komenda wygląda podobnie jak na zdjęciu poniżej, wyślij ją klikając Enter bądź znacznik wysłania:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/534e0b3b-8eab-4a02-9552-d4c1e2f2c6bc)

### Prawidłowe ustawienie roli zostanie potwierdzone komunikatem:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/3c7bce06-0def-4053-9c9e-6970f58554db)

## Ustawienie roli Zweryfikowanego

Rola Zweryfikowanego, czyli jaka ma zostać nadana po akceptacji wniosku przez zarząd ustawiana jest identycznie poza wyborem opcji "Rola Zweryfikowanego" zamiast "Rola Ticketów":

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/2b027375-9910-4d04-a820-e137bc5d0e20)

## Ustawienie kanału wniosków

### Wpisz polecenie /setup channel w okno czatu i wybierz następującą opcję:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/c3241d3d-cc1c-4f13-b3d5-02ff78471d6e)

### Następnie, wybierz opcję "Kanał zgłoszeń":

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/ff5aaa09-1d09-4a88-85ce-4d6c9165b310)

### wybierz opcję "value":

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/6b5af188-b049-4808-84d3-876cd88dac56)

### I wybierz kanał, na który mają trafiać wnioski (WAŻNE: Bot musi mieć uprawnienia do tego kanału, w przeciwnym razie system będzie działać niepoprawnie)

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/1451f24b-5266-44e7-8e8a-d8dd4f8625cf)

### Jeżeli po wprowadzeniu danych komenda wygląda podobnie jak na zdjęciu poniżej, wyślij klikając Enter bądź znacznik wysyłania:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/39145edf-4fb9-46de-bf0d-72049112e8a1)

### Prawidłowe ustawienie kanału zostanie potwierdzone komunikatem:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/fd871643-58d9-4ad2-8232-b9f88a5d3eed)

## Ustawienie kanału logów

Kanał logów, czyli tam gdzie mają się znajdować informacje o wnioskach, jest ustawiana identycznie poza wyborem opcji "Logi Ticketów" zamiast "Kanał zgłoszeń":

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/00f697d1-3929-4817-a37d-087aa7d101d2)

## Reset ustawień serwera

### Aby zmienić dany kanał bądź rolę, wystarczy ustawić je na nowo bądź wyczyścić, nie podając argumentu "value" po wyborze typu, przykładowo:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/f92e97df-bf96-46a8-848d-b0b814e3c8f5)

## Sprawdzanie ustawień serwera

### Aby sprawdzić jakie kanały bądź role są obecnie skonfigurowane użyj polecenia /setup view:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/e8a37118-01d3-4629-b284-7438ecfdcd9e)

### Oto przykładowy widok konfiguracji:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/9ec0ed30-903b-4a57-8e4e-d132968073ca)

## Wysyłanie wiadomości do wniosków

Aby użytkownicy mogli wysyłać wnioski do systemu FDO, należy przesłać na wybrany kanał tzw. "modal wnioskowy".

### Wpisz polecenie /send a następnie wybierz kanał, gdzie ma zostać przesłana wiadomość:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/f8f53870-0d5a-4f4a-9e20-a492b52a7372)

### Poprawne wysłanie zostanie potwierdzone takim komunikatem:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/17132c90-3bc6-440f-81eb-0d69cb0c39da)

## Akceptowanie i odrzucanie wniosków

O to przykład wyglądu wniosku nadesłanego przez użytkownika:

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/dc05e3be-3729-446c-bcdb-1d44e3043ee0)

Aby odrzucić bądź zaakceptować, administrator musi posiadać rolę Weryfikatora, zdefiniowaną wcześniej w ustawieniach.

### Kliknij przycisk "Podejmij akcję":

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/17421db1-cfc3-4736-8636-1cf3c7dec575)

![image](https://github.com/FDO2/FDO-Docs/assets/113863222/88dad05f-38bf-4935-bb99-351445a55474)


### Kilknięcie "Akceptuj" oznacza akceptację wniosku i przesłania go do sprawdzenia przez Zarząd:

### Kliknięcie "Odrzuć" oznacza odmowę wniosku i nie przesłania go do sprawdzenia przez Zarząd i poinformowanie w wiadomości prywatnej użytkownika o odmowie.

# Jeżeli masz jakieś pytania, skontaktuj się z Zarządem FDO bądź Developerami Projektu:

Zarząd FDO:
Vikisio - @viksio
Rote - @rotekojote
Cudius - @cudius

Developerzy FDO:
An3mo - @a3mo
Rawir - @rawir

##
`Created with passion by Rawiros & An3mo from A3 Team ~ 2023`