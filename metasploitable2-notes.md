# Metasploitable 2 — Notatki z ćwiczeń
Data: 2026-12-25
Cel: 192.168.56.8
Atakujący: Kali Linux (192.168.56.7)

## 1. vsftpd 2.3.4 — Backdoor w kodzie źródłowym
- Usługa: vsftpd, port 21
- Podatność: CVE-2011-2523, backdoor wstrzyknięty do archiwum źródłowego
- Metoda: Metasploit — exploit/unix/ftp/vsftpd_234_backdoor
- Wynik: powłoka root bez uwierzytelniania
- Wpływ: pełny zdalny dostęp administracyjny
- Naprawa: aktualizacja do czystej wersji, weryfikacja sum kontrolnych źródeł

## 2. Ingreslock backdoor — błędna konfiguracja
- Usługa: ingreslock, port 1524
- Podatność: otwarta powłoka root bez żadnego uwierzytelniania
- Metoda: nc 192.168.56.8 1524
- Wynik: natychmiastowy dostęp root
- Wpływ: pełna kompromitacja bez eksploitacji — czysty błąd konfiguracji
- Naprawa: usunięcie usługi, audyt wszystkich nasłuchujących portów

## 3. Telnet — transmisja danych w czystym tekście
- Usługa: Telnet, port 23
- Podatność: CWE-319, brak szyfrowania
- Metoda: Wireshark, Follow TCP Stream
- Dowód: hasło "msfadmin" przechwycone w czystym tekście
- Wpływ: kompromitacja danych logowania przy biernym nasłuchu sieci
- Naprawa: wyłączenie telnetu, wymuszenie SSH

## Dodatkowo: łamanie hashy z /etc/shadow (post-exploitation)
- Narzędzie: John the Ripper
- Wynik: 6 z 7 kont złamanych w <1 min (hasła = nazwa użytkownika lub popularne słowa: "batman", "123456789")
- Wpływ: pokazuje ryzyko reużycia haseł na innych systemach
- Naprawa: polityka silnych haseł, MFA, zmiana algorytmu haszowania na SHA-512/bcrypt

## 4. Samba - CVE-2007-2447 (unsername map script command injection)
- Uslugoa: Samba smbd, porty 139/445
- Podatnosc: CVE-2007-2447, wstrzykniecie komendy przez pole "username" w funkcji username map script
- Metoda: Metasploit - exploit/multi/samba/usermap_script
- Payload: cmd/unix/bind_perl (payload typu reverse nie zadzialal, przez problem z routingiem powrotnym)
- Wynik: powloka root bez uwierzytelniania
- Wplyw: pelne zdalne wykonanie kodu (RCE)
- Napraa: aktualizacja Samby, wylaczenie "username map script" 
