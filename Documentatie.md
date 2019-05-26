# Descriere
Aplicatia noastra face managementul unei baze de date. Aceasta a fost dezvoltata in python. O baza de date este un dosar pe disc ce contine fisere in formatul csv care contin valorile din tabele si fisiere cu metadatele asociate unei tabele. 

***

# Etapa 1 - Dezvoltarea aplicatiei
## 1. Managementul bazei de date
(aici vor intra Database creation/deletion/change.
Table creation/deletion/change.)
## 2. Operatii pe tabele
(Operations on tables: record insertion/deletion/update, selection.
Import from/export to one other format: text (tab-separated), CSV, XML, etc.)

Pentru managementul continutului tabelelor s-a creat o clasa care sa tina in memorie datele dintr-o tabela. La initierea clasei, aceasta primeste numele bazei de date si a tabelei vizate si incearca sa le caute pe disc, impreuna cu fisierul de metadate asociat. 
Pentru un obiect de tipul TableOperations se poate schimba oricand tabela pe care se ruleaza. Informatiile despre tabela sunt tinute in memorie astfel: se face o lista de liste ce contine efectiv campurile acesteia, un dictionar ce are ca chei numele coloanelor si ca valoari ordinea lor in tabel si un dictionar ce are ca chei numele coloanelor si ca valori tipul de data al coloanei si, acolo unde este cazul, lungimea acesteia.
Pentru a mentine consistenta cu baza de date se poate face commit schimbarilor facute asupra obiectului pastrat in memorie. Operatia de commit se face din functiile de insert, delete si update.
Functia update foloseste filtre pentru a decide unde sa inlocuiasca valori, nume de coloana si valori noi. Functia insert foloseste nume de coloane si valori si adauga o linie noua in tabel daca datele de intrare sunt valide. Functia delete sterge linii dupa filtrele date ca parametru, iar functia select returneaza un view al tabelei asupra careia s-au aplicat filtre, inclusiv filtre legate de coloanele selectate.
Toate operatiunile suporta ca parametrul legat de numele coloanelor sa fie "*". Acest caz este tratat in metoda filter_columns, care verifica validitatea numelor de coloane primite ca parametru (daca sunt de tipul si lungimea specificate de fisierul de metadate, daca se gasesc in tabel) si returneaza un view continand coloanele selectate.
Operatia de filtrare verifica validitatea dictionarului cu filtre si trateaza diferit operatiile de select si delete. Pentru select se returneaza view-ul asteptat, iar pentru delete se sterg liniile vizate din tabel.
Filtrele se aplica succesiv asupra unui view. Fiecare filtru din dictionar este verificat(sa fie de tipul corect si sa contina valorile asteptate), apoi este aplicat in functie de tipul operatorului dintre filtre. De exemplu, daca avem operatorul "or", orice linie selectata se adauga la view, iar daca avem "and", liniile ce nu corespund se scot din acesta (in caz ca existau deja linii in view, altfel se adauga). Pentru fiecare operatie booleana se verifica tipul de operator si tipul de data al valorilor implicate.
### Cosmina Asofiei
***

## 3. Interfete cu utilizatorul
(Command-line and graphical interface.)

# Etapa 2 - Testare
## 1. Testarea modulelor de management al bazei de date
## 2. Testarea operatiilor pe tabele
## 3. Testarea interfetelor cu utilizatorul

# Etapa 3 - Utilizarea asertiunilor
## 1. Utilizarea aseriunilor in modulul de management al bazei de date
## 2. Utilizarea asertiunilor in operatiile pe tabele
## 3. Utilizarea asertiunilor in codul pentru interfetele cu utilizatorul