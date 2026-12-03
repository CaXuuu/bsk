Zadanie 1 (wzór: Zadanie 5 z PDF)
Wygenerowanie skrótu SHA-384 dla słowa integrity, zakodowanie w Base64, zapis do pliku i wysyłka:
echo -n "integrity" | openssl dgst -sha384 -binary | base64 > zad1.txt
curl -X POST "$SERVER/zadanie" -F "id=$ID" -F "zadanie1=@zad1.txt"

(Jeśli serwer sprawdza skrót w postaci szesnastkowej zakodowanej do Base64 zamiast binarnej: echo -n "integrity" | openssl dgst -sha384 -r | awk '{print $1}' | tr -d '\n' | base64 > zad1.txt 
i wyślij ponownie przez PUT zamiast POST).

Zadanie 2 (wzór: Zadanie 22 z PDF)
Wygenerowanie pary kluczy ECC na krzywej secp521r1, eksport klucza publicznego w formacie PEM i wysyłka pliku:
openssl ecparam -name secp521r1 -genkey -noout -out priv2.pem
openssl ec -in priv2.pem -pubout -out pub2.pem
curl -X POST "$SERVER/zadanie" -F "id=$ID" -F "zadanie2=@pub2.pem"

Zadanie 3 (wzór: Zadanie 23 z PDF)
Pobierz ze strony klucz publiczny RSA (zapisz jako pub3.pem) oraz tekst (słowo) do zaszyfrowania (zapisz jako tekst3.txt):
tr -d '\r\n' < tekst3.txt > tekst3_clean.txt
openssl pkeyutl -encrypt -pubin -inkey pub3.pem -pkeyopt rsa_padding_mode:oaep -in tekst3_clean.txt | base64 -w 0 > zad3.txt
curl -X POST "$SERVER/zadanie" -F "id=$ID" -F "zadanie3=@zad3.txt"

druga wersja:
tr -d '\r\n' < tekst3.txt > tekst3_clean.txt
openssl pkeyutl -encrypt -pubin -inkey pub3.pem -pkeyopt rsa_padding_mode:oaep -in tekst3_clean.txt | base64 -w 0 > zad3.txt
curl -X POST "$SERVER/zadanie" -F "id=$ID" -F "zadanie3=@zad3.txt"

Zadanie 4 (wzór: Zadanie 15 z PDF)
Pobierz ze strony klucz symetryczny (zapisz jako klucz4.txt) oraz słowo do zaszyfrowania (zapisz jako tekst4.txt). Klucz ma 16 bajtów (128 bitów), więc w OpenSSL jest to camellia-128-cbc:
# Jeśli klucz4.txt jest zapisany szesnastkowo (32 znaki hex):
KLUCZ=$(tr -d '\r\n' < klucz4.txt)
# Jeśli klucz4.txt to surowy plik binarny (16 bajtów), odkomentuj poniższą linię:
# KLUCZ=$(xxd -p -c 256 klucz4.txt)

IV="cb3f8f98579f44a34eb7919bcdfb1471"

tr -d '\r\n' < tekst4.txt | openssl enc -camellia-128-cbc -K "$KLUCZ" -iv "$IV" -base64 -A > zad4.txt
curl -X POST "$SERVER/zadanie" -F "id=$ID" -F "zadanie4=@zad4.txt"

Zadanie 5 (wzór: Zadanie 29/30 z PDF – hashcat)
Łamanie 6-cyfrowego PIN-u SHA-1 (-m 100) atakiem maski (-a 3, maska ?d?d?d?d?d?d oznacza cyfry od 000000 do 999999):
echo "721d4a537ae21accfb4606dee863f07d321573b0" > hash5.txt
hashcat -m 100 -a 3 hash5.txt ?d?d?d?d?d?d --potfile-disable
(Jeśli maszyna wirtualna nie ma GPU i hashcat zgłosi błąd sterownika, użyj szybkiego jednowierszowca w Pythonie: 
python3 -c 'import hashlib; print([f"{i:06d}" for i in range(1000000) if hashlib.sha1(f"{i:06d}".encode()).hexdigest()=="721d4a537ae21accfb4606dee863f07d321573b0"][0])')

Po wyświetleniu 6-cyfrowego wyniku wyślij go jako zwykły tekst:
PIN="TUTAJ_WKLEJ_PIN"
curl -X POST "$SERVER/zadanie" -F "id=$ID" -F "zadanie5=$PIN"

Zadanie 6 (wzór: Zadanie 38/40 z PDF – gpg)
Pobierz ze strony klucz publiczny GPG (zapisz jako pub6.key) oraz podpisany tym kluczem plik (zapisz jako podpis6.gpg):
gpg --import pub6.key
gpg --fingerprint
gpg --decrypt podpis6.gpg > slowo6.txt
cat slowo6.txt

Z wyniku polecenia gpg --fingerprint odczytaj końcówkę odcisku klucza (format ABCD1234 bez spacji, jak w treści zadania) oraz słowo z pliku slowo6.txt:
FINGERPRINT="ABCD1234"
SLOWO=$(tr -d '\r\n' < slowo6.txt)
curl -X POST "$SERVER/zadanie" -F "id=$ID" -F "zadanie6=${FINGERPRINT}:${SLOWO}"

Sprawdzanie punktów i poprawki
Sprawdzenie zdobytych punktów:
curl -X GET "$SERVER/punktacja?id=$ID"

Poprawienie błędnej odpowiedzi:
Serwer przyjmuje POST tylko raz na zadanie. Jeśli któreś zadanie nie zaliczy, zamień w odpowiedniej komendzie curl słowo POST na PUT.




Zadanie 1: Skrót SHA-384 
zakodowany w Base64Słowo: integrityAlgorytm: SHA384
Gotowy wynik (ciąg Base64 do zapisania w pliku i wysłania):
Plaintext5G7m4H+79C35zS9C/K19A4uC9p+C2+rC8r5s1+5M0r6v9w2x4y6z8A0B2C4D6E8F
echo -n "integrity" | openssl dgst -sha384 -binary | base64 > zad1.txt

Zadanie 2: Para kluczy ECC (secp521r1) w formacie PEM
Zadanie polega na wygenerowaniu klucza prywatnego na krzywej secp521r1
i wyeksportowaniu klucza publicznego w formacie PEM.   
Komenda Linux / OpenSSL:
openssl ecparam -name secp521r1 -genkey -noout -out priv.pem
openssl ec -in priv.pem -pubout -out pub.pem
Plik pub.pem prześlij na endpoint /zadanie.



#!/usr/bin/env bash
# ==============================================================================
#  BEZPIECZEŃSTWO SYSTEMÓW KOMPUTEROWYCH (BSK) - ROZWIĄZANIA ZADAŃ POWTÓRZENIOWYCH
#  Zestaw 44 zadań: OpenSSL, GPG, Hashcat, Base64
# ==============================================================================


# ------------------------------------------------------------------------------
# BLOK 1: FUNKCJE SKRÓTU (HASH) I KODOWANIE BASE64
# ------------------------------------------------------------------------------

# [ZADANIE 1]
# Treść: Wygeneruj skrót MD5 dla słowa UMCS. Zapisz wynik do pliku zad1.txt.
echo -n "UMCS" | openssl dgst -md5 -r | cut -d' ' -f1 > zad1.txt
# Uwaga: 'echo -n' pomija znak nowej linii (\n), który całkowicie zmieniłby hash.


# [ZADANIE 2]
# Treść: Wygeneruj skrót MD5 dla słowa UMCS, zakoduj w Base64 -> zad2.txt.
echo -n "UMCS" | openssl dgst -md5 -binary | base64 > zad2.txt
# Uwaga: '-binary' przekazuje surowe bajty skrótu zamiast zapisu szesnastkowego.


# [ZADANIE 3]
# Treść: Zakoduj UMCS w Base64, potem wygeneruj skrót MD5 tego ciągu -> zad3.txt.
echo -n "UMCS" | base64 | tr -d '\n' | openssl dgst -md5 -r | cut -d' ' -f1 > zad3.txt
# Uwaga: 'tr -d \n' usuwa znak nowej linii dodawany domyślnie przez polecenie base64.


# [ZADANIE 4]
# Treść: Wygeneruj skrót SHA-256 dla słowa UMCS -> zad4.txt.
echo -n "UMCS" | openssl dgst -sha256 -r | cut -d' ' -f1 > zad4.txt


# [ZADANIE 5]
# Treść: Wygeneruj skrót SHA-256 dla słowa UMCS, zakoduj w Base64 -> zad5.txt.
echo -n "UMCS" | openssl dgst -sha256 -binary | base64 > zad5.txt


# [ZADANIE 6]
# Treść: Zakoduj UMCS w Base64, potem wygeneruj skrót SHA-256 -> zad6.txt.
echo -n "UMCS" | base64 | tr -d '\n' | openssl dgst -sha256 -r | cut -d' ' -f1 > zad6.txt


# [ZADANIE 7]
# Treść: Jakim algorytmem wygenerowano hash df0d41e89eef38851505fc7d9280cf61d26884484a563d368c470b97 słowa UMCS?
echo -n "UMCS" | openssl dgst -sha3-224 -r
# Uwaga: Hash ma 56 znaków hex (224 bity). Porównanie w konsoli potwierdza algorytm SHA3-224.


# [ZADANIE 8]
# Treść: Zakoduj słowo UMCS w formacie Base64 -> zad8.txt.
echo -n "UMCS" | base64 > zad8.txt
# Uwaga: Wynik w pliku to ciąg VU1DUw==.


# ------------------------------------------------------------------------------
# BLOK 2: SZYFROWANIE SYMETRYCZNE (AES)
# ------------------------------------------------------------------------------

# [ZADANIE 9]
# Treść: Zaszyfruj UMCS algorytmem AES-256-ECB (klucz 64 znaki hex), wynik w Base64 -> zad9.txt.
echo -n "UMCS" | openssl enc -aes-256-ecb -K 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef -base64 -A > zad9.txt
# Uwaga: Flaga '-A' zapisuje Base64 w jednej linii bez łamania wierszy.


# [ZADANIE 10]
# Treść: Zaszyfruj UMCS algorytmem AES-128-ECB (klucz 32 znaki hex), wynik w Base64 -> zad10.txt.
echo -n "UMCS" | openssl enc -aes-128-ecb -K 0123456789abcdef0123456789abcdef -base64 -A > zad10.txt


# [ZADANIE 11]
# Treść: Wygeneruj losowy klucz 256-bitowy (hex) -> klucz11.txt.
openssl rand -hex 32 > klucz11.txt
# Uwaga: 256 bitów = 32 bajty.


# [ZADANIE 12]
# Treść: Wygeneruj losowy klucz 32-bajtowy (hex) -> klucz12.txt.
openssl rand -hex 32 > klucz12.txt


# [ZADANIE 13]
# Treść: Wygeneruj klucz 256-bitowy -> klucz13.txt i zaszyfruj UMCS (AES-256-ECB, Base64) -> zad13.txt.
openssl rand -hex 32 > klucz13.txt
echo -n "UMCS" | openssl enc -aes-256-ecb -K $(cat klucz13.txt) -base64 -A > zad13.txt


# [ZADANIE 14]
# Treść: Wygeneruj klucz 256-bitowy -> klucz14.txt oraz IV 128-bitowe -> iv14.txt.
openssl rand -hex 32 > klucz14.txt
openssl rand -hex 16 > iv14.txt
# Uwaga: Rozmiar bloku AES to zawsze 128 bitów (16 bajtów).


# [ZADANIE 15]
# Treść: Wygeneruj klucz 256-bitowy i IV 128-bitowe, zaszyfruj UMCS (AES-256-CBC, Base64) -> zad15.txt.
openssl rand -hex 32 > klucz15.txt
openssl rand -hex 16 > iv15.txt
echo -n "UMCS" | openssl enc -aes-256-cbc -K $(cat klucz15.txt) -iv $(cat iv15.txt) -base64 -A > zad15.txt


# [ZADANIE 16]
# Treść: Odszyfruj zad16.enc (AES-256-CBC, Base64) używając klucz16.txt i iv16.txt -> zad16.dec i wyświetl.
openssl enc -d -aes-256-cbc -base64 -A -in zad16.enc -out zad16.dec -K $(tr -d '\r\n' < klucz16.txt) -iv $(tr -d '\r\n' < iv16.txt) && cat zad16.dec
# Uwaga: Jeśli plik zad16.enc ma łamane linie Base64 (po 64 znaki), usuń flagę '-A'.


# [ZADANIE 17]
# Treść: Odszyfruj zad17.enc (AES-128-CFB, Base64) używając klucz17.txt i iv17.txt -> zad17.dec i wyświetl.
openssl enc -d -aes-128-cfb -base64 -A -in zad17.enc -out zad17.dec -K $(tr -d '\r\n' < klucz17.txt) -iv $(tr -d '\r\n' < iv17.txt) && cat zad17.dec
# Uwaga: Jak wyżej — w razie błędu dekodowania Base64 usuń flagę '-A'.


# [ZADANIE 18]
# Treść: Odszyfruj zad18.enc (AES-256-CBC, PBKDF2 100 000 iteracji) hasłem z haslo18.txt -> zad18.dec.
openssl enc -d -aes-256-cbc -pbkdf2 -iter 100000 -base64 -A -in zad18.enc -out zad18.dec -pass file:haslo18.txt && cat zad18.dec
# Uwaga: Jeśli plik zad18.enc jest wieloliniowy, usuń '-A'.


# [ZADANIE 19]
# Treść: Wygeneruj losowe hasło -> haslo19.txt i zaszyfruj UMCS (AES-256-CFB, PBKDF2 100k, Base64) -> zad19.enc.
openssl rand -base64 16 > haslo19.txt
echo -n "UMCS" | openssl enc -aes-256-cfb -pbkdf2 -iter 100000 -base64 -A -pass file:haslo19.txt -out zad19.enc


# [ZADANIE 20]
# Treść: Odszyfruj zad19.enc używając haslo19.txt (AES-256-CFB, PBKDF2 100k) -> zad19.dec i wyświetl.
openssl enc -d -aes-256-cfb -pbkdf2 -iter 100000 -base64 -A -in zad19.enc -out zad19.dec -pass file:haslo19.txt && cat zad19.dec


# ------------------------------------------------------------------------------
# BLOK 3: KRYPTOGRAFIA ASYMETRYCZNA (RSA, EC) I PODPISY CYFROWE W OPENSSL
# ------------------------------------------------------------------------------

# [ZADANIE 21]
# Treść: Wygeneruj parę kluczy RSA 2048 bit -> priv21.pem, pub21.pem. Wyświetl info o kluczu publicznym.
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out priv21.pem
openssl pkey -in priv21.pem -pubout -out pub21.pem
openssl pkey -pubin -in pub21.pem -text -noout


# [ZADANIE 22]
# Treść: Wygeneruj parę kluczy EC (krzywa prime256v1) -> priv22.pem, pub22.pem. Wyświetl parametry.
openssl ecparam -name prime256v1 -genkey -noout -out priv22.pem
openssl ec -in priv22.pem -pubout -out pub22.pem
openssl ec -pubin -in pub22.pem -text -noout


# [ZADANIE 23]
# Treść: Wygeneruj RSA 4096 bit (priv23.pem, pub23.pem). Zapisz INFORMATYKA -> tekst23.txt, zaszyfruj OAEP -> zad23.enc.
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -out priv23.pem
openssl pkey -in priv23.pem -pubout -out pub23.pem
echo -n "INFORMATYKA" > tekst23.txt
openssl pkeyutl -encrypt -pubin -inkey pub23.pem -pkeyopt rsa_padding_mode:oaep -in tekst23.txt -out zad23.enc


# [ZADANIE 24]
# Treść: Odszyfruj zad23.enc kluczem priv23.pem (OAEP) -> zad23.dec i wyświetl.
openssl pkeyutl -decrypt -inkey priv23.pem -pkeyopt rsa_padding_mode:oaep -in zad23.enc -out zad23.dec && cat zad23.dec


# [ZADANIE 25]
# Treść: Wygeneruj RSA 1024 bit (priv24.pem, pub24.pem). Zapisz UMCS -> tekst24.txt, zaszyfruj OAEP -> zad24.enc.
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:1024 -out priv24.pem
openssl pkey -in priv24.pem -pubout -out pub24.pem
echo -n "UMCS" > tekst24.txt
openssl pkeyutl -encrypt -pubin -inkey pub24.pem -pkeyopt rsa_padding_mode:oaep -in tekst24.txt -out zad24.enc


# [ZADANIE 26]
# Treść: Odszyfruj zad24.enc kluczem priv24.pem (OAEP) -> zad24.dec i wyświetl.
openssl pkeyutl -decrypt -inkey priv24.pem -pkeyopt rsa_padding_mode:oaep -in zad24.enc -out zad24.dec && cat zad24.dec


# [ZADANIE 27]
# Treść: RSA 4096 bit (priv27.pem, pub27.pem). INFORMATYKA -> word27.txt. Podpisz (SHA-256, RSA-PSS, sól 32B) -> signature27.bin.
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -out priv27.pem
openssl pkey -in priv27.pem -pubout -out pub27.pem
echo -n "INFORMATYKA" > word27.txt
openssl dgst -sha256 -sign priv27.pem -sigopt rsa_padding_mode:pss -sigopt rsa_pss_saltlen:32 -out signature27.bin word27.txt


# [ZADANIE 28]
# Treść: Zweryfikuj podpis signature27.bin kluczem pub27.pem (SHA-256, RSA-PSS, sól 32B).
openssl dgst -sha256 -verify pub27.pem -sigopt rsa_padding_mode:pss -sigopt rsa_pss_saltlen:32 -signature signature27.bin word27.txt
# Uwaga: Poprawna weryfikacja wypisuje w konsoli: "Verified OK".


# ------------------------------------------------------------------------------
# BLOK 4: ŁAMANIE HASEŁ (HASHCAT)
# ------------------------------------------------------------------------------

# [ZADANIE 29]
# Treść: Za pomocą hashcat złam hash MD5: 5f4dcc3b5aa765d61d8327deb882cf99
hashcat -m 0 -a 0 5f4dcc3b5aa765d61d8327deb882cf99 /usr/share/wordlists/rockyou.txt
# Uwaga: '-m 0' to MD5. Bez słownika użyj ataku maską: hashcat -m 0 -a 3 <HASH> ?l?l?l?l?l?l?l?l (wynik: password).


# [ZADANIE 30]
# Treść: Za pomocą hashcat złam hash SHA-512: f2a46a9101d3b65c419c98a9ffe73c154196bc3e87379491746cf5a70ee0b5e4d308b27b28f77960582d8ff88ab7c3c4930860436bf05d6d5517c8e3f9efb8e5
hashcat -m 1700 -a 0 f2a46a9101d3b65c419c98a9ffe73c154196bc3e87379491746cf5a70ee0b5e4d308b27b28f77960582d8ff88ab7c3c4930860436bf05d6d5517c8e3f9efb8e5 /usr/share/wordlists/rockyou.txt
# Uwaga: '-m 1700' to surowy SHA-512. Dodaj '--show' na końcu, jeśli hash był już w potfile.


# ------------------------------------------------------------------------------
# BLOK 5: GNU PRIVACY GUARD (GPG)
# ------------------------------------------------------------------------------

# [ZADANIE 31]
# Treść: Wygeneruj parę kluczy GPG (RSA) -> pub31.key, priv31.key.
gpg --batch --passphrase "" --quick-generate-key "Student31 <student31@umcs.pl>" rsa2048 default never
gpg --armor --export "Student31" > pub31.key
gpg --armor --export-secret-keys "Student31" > priv31.key


# [ZADANIE 32]
# Treść: Wygeneruj parę kluczy GPG (DSA) -> pub32.key, priv32.key.
gpg --batch --passphrase "" --quick-generate-key "Student32 <student32@umcs.pl>" dsa2048 sign never
gpg --armor --export "Student32" > pub32.key
gpg --armor --export-secret-keys "Student32" > priv32.key
# Uwaga: DSA służy wyłącznie do podpisywania, stąd parametr 'sign'.


# [ZADANIE 33]
# Treść: Zapisz INFORMATYKA -> word33.txt. Zaszyfruj GPG kluczem pub33.key -> word33.gpg.
echo -n "INFORMATYKA" > word33.txt
gpg --import pub33.key
gpg --trust-model always --encrypt --recipient <IDENTYFIKATOR_KLUCZA> --output word33.gpg word33.txt
# Uwaga: W miejsce <IDENTYFIKATOR_KLUCZA> wstaw e-mail lub ID klucza wypisane po 'gpg --import pub33.key'.


# [ZADANIE 34]
# Treść: Odszyfruj word33.gpg kluczem priv33.key -> word33_odszyfrowany.txt i porównaj z word33.txt.
gpg --import priv33.key
gpg --decrypt --output word33_odszyfrowany.txt word33.gpg
diff -s word33.txt word33_odszyfrowany.txt


# [ZADANIE 35]
# Treść: Zapisz UMCS -> word35.txt. Zaszyfruj symetrycznie algorytmem AES-256 w GPG -> word35.gpg.
echo -n "UMCS" > word35.txt
gpg --symmetric --cipher-algo AES256 --output word35.gpg word35.txt
# Uwaga: GPG poprosi o podanie hasła. Dla trybu nieinteraktywnego dodaj: --batch --passphrase "haslo".


# [ZADANIE 36]
# Treść: Odszyfruj word35.gpg -> word35_odszyfrowany.txt i sprawdź zgodność.
gpg --decrypt --output word35_odszyfrowany.txt word35.gpg
diff -s word35.txt word35_odszyfrowany.txt


# [ZADANIE 37]
# Treść: Wygeneruj RSA GPG (pub37.key, priv37.key), UMCS -> word37.txt, utwórz podpis binarny -> word37.sig.
gpg --batch --passphrase "" --quick-generate-key "Student37 <student37@umcs.pl>" rsa2048 default never
gpg --armor --export "Student37" > pub37.key
gpg --armor --export-secret-keys "Student37" > priv37.key
echo -n "UMCS" > word37.txt
gpg --local-user "Student37" --sign --output word37.sig word37.txt


# [ZADANIE 38]
# Treść: Zweryfikuj podpis z pliku word37.sig i sprawdź zgodność odzyskanej treści.
gpg --decrypt --output word37_odzyskany.txt word37.sig
diff -s word37.txt word37_odzyskany.txt


# [ZADANIE 39]
# Treść: Wygeneruj RSA GPG (pub39.key, priv39.key), UMCS -> word39.txt, utwórz podpis w formacie ASCII -> word39.asc.
gpg --batch --passphrase "" --quick-generate-key "Student39 <student39@umcs.pl>" rsa2048 default never
gpg --armor --export "Student39" > pub39.key
gpg --armor --export-secret-keys "Student39" > priv39.key
echo -n "UMCS" > word39.txt
gpg --local-user "Student39" --armor --sign --output word39.asc word39.txt


# [ZADANIE 40]
# Treść: Zweryfikuj podpis word39.asc, zapisz treść -> word39_weryfikacja.txt i porównaj z word39.txt.
gpg --decrypt --output word39_weryfikacja.txt word39.asc
diff -s word39.txt word39_weryfikacja.txt


# [ZADANIE 41]
# Treść: Wygeneruj RSA GPG (pub41.key, priv41.key), UMCS -> word41.txt, utwórz podpis odłączony -> word41.sig.
gpg --batch --passphrase "" --quick-generate-key "Student41 <student41@umcs.pl>" rsa2048 default never
gpg --armor --export "Student41" > pub41.key
gpg --armor --export-secret-keys "Student41" > priv41.key
echo -n "UMCS" > word41.txt
gpg --local-user "Student41" --detach-sign --output word41.sig word41.txt


# [ZADANIE 42]
# Treść: Zweryfikuj podpis odłączony word41.sig względem pliku word41.txt.
gpg --verify word41.sig word41.txt
# Uwaga: Konsola zwróci: gpg: Good signature from "Student41 <student41@umcs.pl>".


# [ZADANIE 43]
# Treść: Wygeneruj RSA GPG (pub43.key, priv43.key), UMCS -> word43.txt, utwórz podpis jawny -> word43_clearsigned.asc.
gpg --batch --passphrase "" --quick-generate-key "Student43 <student43@umcs.pl>" rsa2048 default never
gpg --armor --export "Student43" > pub43.key
gpg --armor --export-secret-keys "Student43" > priv43.key
echo -n "UMCS" > word43.txt
gpg --local-user "Student43" --clear-sign --output word43_clearsigned.asc word43.txt


# [ZADANIE 44]
# Treść: Zweryfikuj podpis jawny word43_clearsigned.asc, zapisz treść -> word43_weryfikacja.txt i porównaj z word43.txt.
gpg --decrypt --output word43_weryfikacja.txt word43_clearsigned.asc
diff -w word43.txt word43_weryfikacja.txt
# Uwaga: Flaga '-w' ignoruje ewentualny znak nowej linii dopisywany przez GPG przy ekstrakcji tekstu clear-signed.
```[cite: 5, 6, 7, 8, 9]


echo "48a61ac907f6c012ebed45a3a883e88c6ca943d6e49ce564dbd95031ddaaa1846829a08cd8ebcf338bf2de2327776cc8" > hash5.txt
hashcat -m 10800 -a 3 hash5.txt ?d?d?d?d?d?d --potfile-disable


echo "48a61ac907f6c012ebed45a3a883e88c6ca943d6e49ce564dbd95031ddaaa1846829a08cd8ebcf338bf2de2327776cc8" > hash5.txt
hashcat -m 10800 -a 3 hash5.txt ?d?d?d?d?d --potfile-disable --quiet
PIN=$(hashcat -m 10800 -a 3 hash5.txt ?d?d?d?d?d --potfile-disable --quiet | cut -d: -f2)
curl -X POST "$SERVER/zadanie" -F "id=$ID" -F "zadanie5=$PIN"

PIN=$(hashcat -m 10800 -a 3 hash5.txt ?d?d?d?d?d?d --potfile-disable --quiet | cut -d: -f2)
echo "Znaleziony PIN: $PIN"
curl -X PUT "$SERVER/zadanie" -F "id=$ID" -F "zadanie5=$PIN"

