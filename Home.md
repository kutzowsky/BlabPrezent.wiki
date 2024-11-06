# Informacje ogólne 
Bot do obsługi loterii mikołajkowej w pewnym serwisie mikroblogowym napisany w Pythonie. Bot jest podpięty pod konto użytkownika i reaguje na wiadomości tekstowe z prostymi komendami.

## Fazy loterii
1. Uczestnicy zgłaszają się do udziału.
2. Zamknięcie listy i losowanie kto komu kupuje prezent.
3. Zbieranie potwierdzeń wysyłki i odbioru.
4. Zamknięcie loterii, gdy wszyscy otrzymają swoje prezenty.


# Technikalia

## Wymagania
* Python 3.x (w momencie pisania tego tekstu projekt był testowany na wersji 3.13),
* SQLite,
* serwer do hostowania (przykładowy woorkbook Ansible konfigurujący Debiana jest w katlogu `infra`),
* (opcjonalnie) [Supervisor](http://supervisord.org) do uruchamiania bota, restartów w razie błędów itd.