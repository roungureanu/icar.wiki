# Descriere
Aplicatia noastra face managementul unei baze de date. Aceasta a fost dezvoltata folosind limbajul de programare Python. O baza de date este un dosar pe disc ce contine fisiere in formatul csv care contin valorile din tabele si fisiere cu metadatele asociate unei tabele. 
Testarea s-a facut cu ajutorul modulului unittest din python, care suporta si mocking-ul, code coverage-ul a fost verificat folosidnd modulul coverage iar etapa de asertiuni a fost realizata folosind asertiunile prezente in limbajul Python.

***

# Etapa 1 - Dezvoltarea aplicatiei
## 1. Managementul bazei de date
In cadrul acestui modul au fost implementate 11 functii, dintre care patru tin de managementul bazelor de date, si restul de cel al tabelelor si formatul acestora. In continuare, va fi prezentata fiecare functie, alaturi de scopul acesteia si modul in care se foloseste de fisiere pe disc pentru a stoca informatiile necesare.
* create_database(database_name) - Aceasta functie este folosita pentru a crea o baza de date noua. Singurul parametru de care are nevoie este numele bazei de date nou create. Inainte de crearea directorului pe disc, se verifica daca parametrul primit este valid, adica daca are tipul corect (string) si daca este alfa-numeric. Daca nu exista deja un director cu acest nume, el va fi creat si se va trimite un raspuns pozitiv. In caz contrar, se va trimite un mesaj de eroare, spre exemplu: `Error: Database already exists`. Numele directorului creat va fi intodeauna transformat in UPPERCASE indiferent de cum este trimis de client.
* delete_database(database_name) - La fel ca functia de creare, aceasta functie primeste ca parametrul doar numele bazei de date. Vor fi verificati parametrii daca corespund tipurilor de date cerute, iar in caz ca nu sunt valizi, se va trimite un mesaj de eroare. Se cauta directorul cu numele respectiv pe disc, iar daca acesta nu exista, se va trimite un alt mesaj de eroare ce indica faptul ca baza de date nu poate fi stearsa pentru ca nu exista. In cazul in care acesta exista, el va fi sters si functia va returna un mesaj pozitiv.
* database_exists(database_name) - O functie care primeste ca parametru numele bazei de date si care va returna un boolean in functie de existenta bazei de date: True daca aceasta exista, False daca nu exista.
* list_databases() - O functie care nu primeste niciun parametru si care va returna o lista cu toate bazele de date existente.
* list_tables() - O functie care nu primeste niciun parametru si care va returna o lista cu toate tabelele existente.
* create_table(database_name, table_name, columns, types, sizes) - Functia de creare a unui tabel primeste 5 parametri: numele bazei de date, numele tabelului, lista de coloane, lista de tipuri si lista de dimensiuni. Acestia vor fi verificati daca corespund tipurilor de date necesare si se va returna un cod de eroare potrivit. Se va verifica existenta directorului asociat cu baza de date precum si lipsa fisierului asociat cu tabelul, iar in cazul in care acestea nu sunt bune, se va returna cate un cod de eroare respectiv. Listele columns, types si sizes trebuie sa aiba aceeasi dimensiune. Tipurile coloanelor trebue sa fie dintre [`TEXT`, `NUMERIC`, `BOOLEAN`]. Doar pentru tipul de date TEXT va fi luata in considerare dimensiunea, adica valoare din lista sizes respectiv. Pe langa fisierul in care vor fi stocate datele din tabel, in forma csv, aceasta functie va crea si un fisier cu metadate pt tabelul respectiv, in care vor fi stocate numele colonelor, tipul acestora si dimensiunile lor, date care vor fi utilizate la validarea inserarilor in tabel.  
* delete_table(database_name, table_name) - Functia de stergere a unui tabel primeste ca parametri numele bazei de date si numele tabelului. Daca unul dintre acestea nu se gasesc pe disc, se va returna un mesaj de eroare iar in caz contrar, fisierul cu datele din tabel dar si fisierul cu metadate vor fi sterse.
* rename_table(database_name, old_table_name, new_table_name) - Functia de redenumire a unui tabel primeste 3 parametri: numele bazei de date, numele vechi al tabelului si numele cu care acesta va fi redenumit. Se va verifica daca parametrii sunt valizi din punctul de vedere al tipurilor de date. Se va verifica existenta bazei de date si a tabelului pe disc dar si lipsa unui fisier cu numele nou al tabelului. In cazul in care se trece peste aceste verificari, fisierele specifice tabelului vor fi redenumite cu numele nou.
* remove_column(database_name, table_name, column_name) - Functia de stergere a unei coloane in cadrul unui tabel primeste 3 parametri: numele bazei de date, numele tabelului si numele coloanei ce urmeaza a fi scoasa. La fel ca in celelalte functii, se verifica tipurile parametrilor si daca stergerea este posibila, adica daca exista coloana in cadrul tabelului din acea baza de date. In cazul in care aceasta exista, in fisierul de date coloana va fi stearsa atat din header-ul csv-ului cat si din fiecare linie ce reprezinta o instanta din tabel dar si din fisierul de metadate.
* rename_column(database_name, table_name, old_column_name, new_column_name) - Functia de redenumire a unei coloane primeste 4 parametri: numele baze de date,  numele tabelului, numele curent al coloanei si numele cu care va fi inlocuit. Dupa verificarea parametrilor si validarea existentei fisierelor, coloana va fi redenumita atat in fisierul de date cat si in cel de metadate.
* add_column(database_name, table_name, column_name, column_type, column_size) - Functia de adaugare a unei coloane noi primeste ca parametri numele bazei de date,  numele tabelului, numele coloanei, si tipul si dimensiunea ei. Dupa validarea parametrilor si verificarea existentei fisierelor pe disc, se va adauga o coloana noua in fisierul de date iar in fisierul de metadate va fi definita aceasta noua coloana. In cazul in care in tabelul respectiv exista deja o coloana cu acel nume, functia va returna un mesaj de eroare. In cazul in care tabelul contine deja instante care nu au valori pentru coloana nou creata, se va adauga valoarea NULL.
### Unghianu Anda
***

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

## 3. Export-ul si Import-ul unei tabele.

Aplicatia permite efectuare unui export/import in format XML a unei tabele dintr-o baza de date. Am implementat un parser care permite citirea unui fisier XML si transformarea elementelor in obiecte specifice Python. 

In momentul in care se realizeaza un export, aplicatia preia intrarile din tabela, cat si metadatale (informatii despre coloane), si creaza o ierarhie de obiecte specifica documentului in cauza. Aceasta ierarhie de elemente poate fi scrisa intr-un fisier pe disc (in format XML) si in felul acesta se realizeaza export-ul. 

Pentru realizarea import-ului se citeste fisierul ce doreste a fi importat, si se creaza obiecte Python asociate acestui document. Aceste obiecte sunt folosite pentru a obtine metadatele si intrarile din tabela si sunt folosite atunci cand se apeleaza din modulul table_operations.py functiile pentru a crea o tabela si pentru a insera intrari in aceasta. In momentul in care se realizeaza un import se valideaza faptul ca fisierul XML-ul este conform specificatiilor.

### Ungureanu Robert-Mihail

## 4. Interfete cu utilizatorul

## 4.1 Interfata grafica

Interfata grafica a fost realizata in Python si consta intr-o aplicatie de tip Desktop. Aceasta are acces la modulele pentru interactiunea cu bazele de date si cu tabelele si ofera utilizatorului un mecanism prin care sa interactioneze cu acestea. Interfata grafica este alcatuita din mai multe module care reprezinta cate o pagina.

In total exista 13 pagini:
- Pagina principala:
    =>  Se poate deschide o baza de date (baza de date curenta, care va fi folosita pentru urmatoarele operatii), se poate deschide un tabel si se pot efectua operatii asupra acestuia (inserari, actualizari, stergeri), cat si asupra bazei de date (cum ar fi creare de tabele noi, stergeri de tabele, stergeri de baze de date). Pagina principala afiseaza si mesaje de succes/eroare cat si baza de date si tabela selectata.
- Pagina pentru creat baze de date
    => Contine un input pentru a introduce numele bazei de date, butoane pentru confirmat si pentru navigat inapoi.
- Pagina pentru sters baze de date
    => Contine un meniu pentru a selecta baza de date care sa fie stearsa cat si butoane pentru confirmat si navigat inapoi.
- Pagina pentru creat tabele
    => Contine input pentru numele tabelei, si input pentru a introduce un nume de coloana, tipul acestei coloane si dimensiunea ei. Exista butoane ce permit adaugarea de astfel de input-uri noi astfel incat sa pot fi create mai multe coloane deodata. De asemenea exista butoane pentru a sterge aceste fragmente de meniu.
- Pagina pentru sters tabele
    => Contine meniu pentru sters o tabela dintr-o baza de date, pe baza numelui acesteia
- Pagina pentru vizualizat intrarile din tabela selectata
    => Contine butoane in functie de coloanele din tabela si se pot alege pentru fiecare coloana o valoare si un operator pe baza caruia sa se faca comparatia cu valoarea aleasa (cum ar fi operatorul de egalitate, diferit, mai mare, etc.). Pagina ofera si suport pentru a alege daca filtrarea pe baza a mai multor coloane sa foloseasca operatorul logic AND sau OR.
    => Intrarile filtrate sunt afisate intr-un chenar care poate fi scrolled atat pe orizontala cat si pe verticala.
    => Se poate realiza de asemenea si o proiectie a anumitor campuri astfel incat sa nu fie afisate toate coloanele.
- Pagina pentru inserat intrari noi in tabela selectata
    => Contine intrari generate dinamic in functie de coloanele din tabela si butoane pentru confirmat inserarea respectiv pentru navigat inapoi
- Pagina pentru sters intrari
    => Contine o serie de butoane si de intrari (generate dinamic in functie de coloanele din tabel) care permit filtrarea intrarilor si stergerea celor care respecta aceste conditii. Filtrarea se realizeaza in mod similar ca pe pagina pentru vizualizat intrarile dintr-o tabela.
- Pagina pentru actualizat intrari
    => Similara cu pagina pentru sters/vizualizat intrari. Contine intrari pentru a specifica cu ce valori sa fie actualizate intrarile filtrate.
- Pagina pentru export
    => Contine butoane pentru a alege calea directorului in care sa se faca export. In cazul in care fisierul destinatie exista deja, se va genera un alt nume si se va face export-ul abia cu un nume de fisier care nu este folosit.
- Pagina pentru import
    => Contine butoane pentru a alege de pe disc fisierul care contine XML-ul folosit pentru realizarea import-ului/
- Pagina pentru adaugat coloane
    => Contine intrari pentru a alege numele noii coloane, tipul acesteia, dimensiuna ei si functia pentru adaugat coloana si pentru navigat pe pagina anterioara.
- Pagina pentru eliminat coloane
    => Contine un meniu folosit pentru a selecta coloana ce trebuie eliminata, buton de confirmare si buton pentru navigat inapoi.

### Ungureanu Robert-Mihail

## 4.2 Interfata de la linia de comanda
Interactionarea cu utilizatorul la linia de comanda se realizeaza prin introducerea comenzilor cu sintaxa asemanatoare cu SQL. Modulul interactioneaza cu functiile care indeplinesc operatii pe baza de date si pe tabele, trateaza eventualele erori aparute si trimite utilizatorului mesajul cu rezultatul sau interogararea ceruta.

Comenzi care interactioneaza cu baza de date (modulul database_operations):
- `CREATE DATABASE *DATABASE_NAME*` Se apeleaza functia create_database. Numele bazei de date trebuie sa fie format din caractere alfanumerice extrase cu expresii regulate "create database ([a-z 0-9]+)". In cazul unei erori de parsare se afiseaza mesajul "Parse exception". Alte erori afisate sunt tratate de functia apelata.
- `DELETE DATABASE *DATABASE_NAME*` Comanda de stergere a bazei de date apeleaza functia delete_database. 
- `CREATE TABLE *TABLE_NAME* (IN *DATABASE_NAME* ?) (*COLUMN_NAME_1* *COLUMN_TYPE_1* *COLUMN_SIZE_1*, ...)` Se apeleaza functia create_table. Structura unei coloane este exprimata prin trei valori: NAME TYPE SIZE, grupurile fiind separate prin virgula. Numai in cazul unei coloane de tip boolean este permisa lipsa valorii SIZE.
- `DELETE TABLE *TABLE_NAME* (IN *DATABASE_NAME* ?)` Se apeleaza functia delete_database.
- `RENAME TABLE *OLD_TABLE_NAME* INTO *NEW_TABLE_NAME* (IN *DATABASE_NAME* ?)` Se apeleaza functia rename_table.
- `ALTER TABLE *TABLE_NAME* IN *DATABASE_NAME* DROP COLUMN *COLUMN_NAME*` Se apeleaza functia drop_column.
- `ALTER TABLE *TABLE_NAME* IN *DATABASE_NAME* ADD COLUMN *COLUMN_NAME* *DATA_TYPE* *COLUMN_SIZE*` Se apeleaza functia add_column.
- `ALTER TABLE *TABLE_NAME* IN *DATABASE_NAME* RENAME COLUMN *OLD_COLUMN_NAME* TO *NEW_COLUMN_NAME*` Se apeleaza functia rename_column.

Comenzi care interactioneaza cu modului pentru operatii pe tabele (table_operatios):
- `SET DATABASE *DATABASE_NAME*` Am creat o comanda separata pentru a evita specificarea bazei de date in fiecare comanda ulterioara. Astfel se pot realiza comenzi multiple pe aceeasi baza de date.
- `INSERT INTO *TABLE_NAME* (*COLUMN_1*, *COLUMN_2*, ...) VALUES (*VALUE_1*, *VALUE_2*, ...)` In comanda INSERT, ca si in cele ulterioare, daca baza de date nu este specificata se afiseaza mesajul "No database is set. Use command:\nSET DATABASE *DATABASE_NAME*". Dupa parsare, se apeleaza functia insert.
- `SELECT *COLUMNS* FROM *TABLE_NAME* WHERE *COLUMN_1* *OP_1* *VALUE_!* *UNIQUE_OP_BOOL* *COLUMN_2* *OP_2* *VALUE_2* *UNIQUE_OP_BOOL* ...` Dupa parsare, se apeleaza functia select.
- `UPDATE *TABLE_NAME* SET *COLUMN_1* = *VALUE_1*, *COLUMN_2* = *VALUE_2*, ... WHERE *CONDITION*` Dupa parsare, se apeleaza functia update.
- `EXPORT *TABLE_NAME* IN *DATABASE_NAME* AT PATH *EXPORT_FILE_PATH*.xml` Dupa parsare, se apeleaza functia export.
- `IMPORT *TABLE_NAME* IN *DATABASE_NAME* AT PATH *IMPORT_FILE_PATH*.xml` Dupa parsare, se apeleaza functia import.

### Popa Ileana

# Etapa 2 - Testare
## 1. Testarea modulelor de management al bazei de date
In cadrul acestui modul, au fost adaugate 57 de unit-teste. In continuare, vom prezenta testele pentru fiecare functie implementata alaturi de rezultatul asteptat al functiei apelate.
* create_database - 3 teste: 
  * nume de db valid: `(0, 'Success: Database created.')`
  * nume de db invalid: `(1, 'Error: Invalid database name.')`
  * nume de db care deja exista: `(1, 'Error: Database already exists.')`
* delete_database - 3 teste:
  * nume de db valid: `(0, 'Success: Database deleted.')`
  * nume de db invalid: `(1, 'Error: Invalid database name.')`
  * nume de db care nu exista: `(1, 'Error: Database doesn't exist.')`
* create_table - 8 teste:
  * parametri valizi: `(0, 'Success: Table created.')`
  * nume de db care nu exista: `(1, 'Error: Database doesn't exist.')`
  * nume de db invalid: `(1, 'Error: Invalid database name.')`
  * nume de tabel invalid: `(1, 'Error: Invalid table name.')`
  * nume de tabel care deja exista: `(1, 'Error: Table already exists.')`
  * lista types invalida: `(1, 'Error: Invalid column types.')`
  * lista sizes cu valori foarte mari: `(0, 'Success: Table created.')`
  * lista columns invalida: `(1, 'Error: Invalid column name.')`
* delete_table - 5 teste:
  * parametri valizi: `(0, 'Success: Table deleted.')`
  * nume de db care nu exista: `(1, 'Error: Database doesn't exist.')`
  * nume de db invalid: `(1, 'Error: Invalid database name.')`
  * nume de tabel care nu exista: `(1, 'Error: Table doesn\'t exist.')`
  * nume de tabel invalid: `(1, 'Error: Invalid table name.')`
* database_exists: 3 teste:
  * db care exista: `True`
  * db care nu exista: `False`
  * nume de db invalid: `(1, 'Error: Invalid database name.')`
* list_databases: 2 teste:
  * verificare tip corect (sa returneze o lista) 
  * verificare ca un db abia creat se afla in lista
* list_tables: 2 teste:
  * verificare tip corect (sa returneze o lista) 
  * verificare ca un tabel abia creat se afla in lista
* rename_table: 7 teste:
  * parametri valizi: `(0, 'Success: Table renamed.')`
  * nume de db care nu exista: `(1, 'Error: Database doesn't exist.')`
  * nume de tabel nou care deja exista: `(1, 'Error: New table already exists.')`
  * nume de tabel vechi care nu exista: `(1, 'Error: Old table doesn't exist.')`
  * nume de db invalid: `(1, 'Error: Invalid database name.')`
  * nume de tabel vechi invalid: `(1, 'Error: Invalid old table name.')`
  * nume de tabel nou invalid: `(1, 'Error: Invalid new table name.')`
* add_column: 8 teste:
  * parametri valizi: `(0, 'Success: Column added.')`
  * nume de db invalid: `(1, 'Error: Invalid database name.')`
  * nume de tabel invalid: `(1, 'Error: Invalid table name.')`
  * nume de coloana invalid: `(1, 'Error: Invalid column name.')`
  * tip de coloana invalid: `(1, 'Error: Invalid type.')`
  * nume de db care nu exista: `(1, 'Error: Database doesn't exist.')`
  * nume de tabel care nu exista: `(1, 'Error: Table doesn't exist.')`
  * nume de coloana care deja exista: `(1, 'Error: Column already exists.')`
* rename_column: 9 teste:
  * parametri valizi: `(0, 'Success: Column renamed.')`
  * nume de db invalid: `(1, 'Error: Invalid database name.')`
  * nume de tabel invalid: `(1, 'Error: Invalid table name.')`
  * nume de coloana veche invalid: `(1, 'Error: Invalid old column name.')`
  * nume de coloana noua invalid: `(1, 'Error: Invalid new column name.')`
  * nume de db care nu exista: `(1, 'Error: Database doesn't exist.')`
  * nume de tabel care nu exista: `(1, 'Error: Table doesn't exist.')`
  * nume de coloana veche care nu exista: `(1, 'Error: Column doesn't exist.')`
  * nume de coloana noua care deja exista: `(1, 'Error: Column already exists.')`
* remove_column: 7 teste:
  * parametri valizi: `(0, 'Success: Column renamed.')`
  * nume de db invalid: `(1, 'Error: Invalid database name.')`
  * nume de tabel invalid: `(1, 'Error: Invalid table name.')`
  * nume de coloana invalid: `(1, 'Error: Invalid column name.')`
  * nume de db care nu exista: `(1, 'Error: Database doesn't exist.')`
  * nume de tabel care nu exista: `(1, 'Error: Table doesn't exist.')`
  * nume de coloana care nu exista: `(1, 'Error: Column doesn't exist.')`
### Unghianu Anda
***

## 2. Testarea operatiilor pe tabele

Prima verificare a fost facuta asupra modului in care modulul verifica validitatea parametrilor bazei de date (numele acesteia, numele tabelului, al fisierului de metadate etc). S-au dat la intrare date valide si date invalide (nume gresite te db sau tabel) si s-a verificat daca se creeaza sau nu obiectul. O eroare care a fost identificata aici a fost ca la functia care seteaza un nou tabel se schimba numele tabelului tinut in memorie. Asta nu afecteaza cu nimic operatiile ulterioare, pentru ca nu se schimba si componenta valorilor din memorie, dar ar fi de preferat sa avem in memorie numele corect.

Apoi se verifica daca tabelele de pe disc sunt incarcate corect in memorie: daca numele coloanelor, datele, metadatele corespund.

O alta verificare a fost facuta pentru operatiile booleene. Ce se intampla daca dam un operator boolean neacceptat ca parametru, sau tipuri de date nesuportate etc.

Functia de filtrare e verificata cu diferiti operatori intre filtre, cu valori care corespund sau nu tipurilor de date acceptate, dar si cu valori corecte, pentru a vedea daca primim rezultatul asteptat.

Toate functiile de validitate si filtrare au fost verificate sa dea verdictele asteptate. Cu toate acestea, am testat si functiile de insert, select, delete, update, care sunt combinatii ale acestora, pentru a ne asigura ca acestea au fost folosite corect in cazul functiilor principale.

Verificarile s-au facut creand obicte similare cu cele pe care le asteptam de la functii si compararea lor cu ceea ce am obtinut sau prin verificarea existentei unui anumit obiect pe disc, sau prin compararea rezultatelor dupa ce s-au folosit functii cu scopuri opuse, de exemplu import si export.

S-a tinut cont si de rezultatul modulului de coverage, care arata liniile ce nu au fost testate. Desi unele pareau corecte la prima vedere, s-au facut verificarile pentru un plus de siguranta la cat mai multe dintre ele.
### Cosmina Asofiei
***

## 3. Testarea parser-ului de XML-uri

Am scris 23 de teste pentru parser-ul de XML-uri. Testele au fost scrise si pentru a testa functiile ce scriu pe disc obiectele asociate unor elemente XML cat si pentru functiile ce construiesc ierarhia de obiecte pe baza unui fisier XML.

Testele scrise sunt urmatoarele:
- teste pentru fisiere XML cu tag-uri valide
- teste pentru fisiere XML cu tag-uri invalide - caz in care ne asteptam ca fisierul sa nu fie parsat si sa nu obtinem o ierarhie de obiecte
- teste pentru scrierea pe disc a obiectelor asociate unor elemente dintr-un document XML (Cu sau fara identare)

### Ungureanu Robert-Mihail

## 4. Testarea interfetelor cu utilizatorul
## 4.1 Testarea interfetei grafice

Am scris 57 de teste pentru interfata grafica. A fost testata fiecare pagina in parte (asadar fiecare modul asociat unei pagini).
Pentru fiecare pagina au fost scrise teste pentru a valida faptul ca butoanele/meniurile/input-urile sunt create si au fost testate si functiile de callback asociate butoanelor. Functiile pentru interactiunae cu baza de date si tabelele au fost mocked.

Pentru cele 13 pagini s-au scris urmatoarele teste
- Pagina principala:
    =>  Teste pentru creat butoanele, teste pentru functiile de callback (navigare pe alte pagini), teste pentru mesajele de eroare si de succes afisate
- Pagina pentru creat baze de date
    => Teste pentru crearea butoanelor, teste pentru functiile de callback asociate butonului de confirmare a crearii bazei de date (nume de baza de date specificat valid in input respectiv nume de baza de date invalid in input-ul de pe pagina).
- Pagina pentru sters baze de date
    => Teste pentru crearea butoanelor, teste pentru functia de callback (stergerea unei baze de date, stergerea bazei de date selectata)
- Pagina pentru creat tabele
    => Teste pentru creat meniul, butoanele, intrarile asociate coloanelor noi, teste pentru functiile de callback
- Pagina pentru sters tabele
    => Teste pentru crearea butoanelor si pentru functiile de callback.
- Pagina pentru vizualizat intrarile din tabela selectata
    => Teste pentru crearea de butoane, vizualizat intrarile si functiile de callback pentru filtrat intrarile.
- Pagina pentru inserat intrari noi in tabela selectata
    => Teste pentru creat butoane si inserat atat intrari noi valide cat si invalide.
- Pagina pentru sters intrari
    => Test pentru crearea paginii, filtrat intrari si functia de callback
- Pagina pentru actualizat intrari
    => Test pentru crearea paginii si efectuat actualizari atat valide cat si invalide (prin intermediul functiei de callback.)
- Pagina pentru export
    => Teste pentru crearea paginii si efectuarea export-ului (atat intr-un director in care deja exista fisierul de export cat si pentru director in care nu exista fisierul. S-a folosit mocking pentru functiile de sistem care verifica daca un fisier exista pe disc)
- Pagina pentru import
    => Teste pentru crearea paginii si pentru callback-ul de efectuare a import-ului (atat dintr-un fisier valid cat si dintr-un fisier invalid)
- Pagina pentru adaugat coloane
    => Teste pentru crearea paginii si pentru functia de callback
- Pagina pentru eliminat coloane
    => Teste pentru crearea paginii si pentru functia de callback

### Ungureanu Robert-Mihail

## 4.2 Testarea interfetei de la linia de comanda

Testarea interfetei la lina de comanda foloseste mock-uri pentru functiile apelate pentru baza de date si tabele, astfel incat putem verifica daca acestea au fost apelate cu parametrii potriviti.

- `test_create_database` 
Input "create database fruits". Functia create_database a fost apelata cu parametrul "fruits".

- `test_delete_database`
Input "delete database fruits". Functia delete_database a fost apelata cu parametrul "fruits".

- `test_create_table`
Input "create table dogs in friends (name text 20, age numeric 10, smart boolean)". Functia create_table a fost apelata cu parametrii "friends", "dogs", ["name", "age", "smart"], ['text', 'numeric', 'boolean'], [20, 10, 0].

- `test_delete_table`
Input "delete table pisici in friends". Functia delete_table a fost apelata cu parametrii "friends", "pisici".

- `test_rename_table`
Input "rename table pisici into dusmani in friends". Functia rename_table a fost apelata cu parametrii "friends", "pisici", "dusmani".

- `test_alter_table_drop_column`
Input "alter table dogs in friends drop column smart". Functia remove_column a fost apelata cu parametrii "friends", "dogs", "smart".

- `test_alter_table_add_column`
Input "alter table dogs in friends add column size numeric 30". Functia add_column a fost apelata cu parametrii 'friends', 'dogs', 'size', 'numeric', '30'.

- `test_alter_table_rename_column`
Input alter table dogs in friends rename column size to weight. Functia rename_column a fost apelata cu parametrii 'friends', 'dogs', 'size', 'weight'.

- `test_set_database`
Input "set database test". "Current database: TEST ready for INSERT, SELECT, ...".

- `test_insert`
Input "insert into dogs (name, age, weight, colour) values (toto, 12, 10, white)". Functia insert din table_operations este apelata cu ['NAME', 'AGE', 'WEIGHT', 'COLOUR'], ['toto', '12', '10', 'white'].

- `test_select`
Input "select name, weight, colour from dogs where name eq toto and age lt 15". Functia select din table_operations este apelata cu {'op_bool': 'AND', 'NAME': {'operator': 'EQ', 'value': 'toto'}, 'AGE': {'operator': 'LT', 'value': '15'}}, ['NAME', 'WEIGHT', 'COLOUR'].

- `test_update`
Input "update dogs set name = toto where name eq tototo". Functia update din table_operations este apelata cu parametrii {'op_bool': '', 'NAME': {'operator': 'EQ', 'value': 'tototo'}}, ['NAME'], ['toto'].

- `test_export`
Input "export dogs in friends at path path\\myexport.xml". Functia export din table_operations este apelata cu parametrul 'path\\myexport.xml'.

- `test_import`
Input "import generic_dogs in friends at path path\\myimport.xml". Functia import_ din table_opearations este apelata cu parametrul 'path\\myimport.xml'.

### Popa Ileana

# Etapa 3 - Utilizarea asertiunilor
## 1. Utilizarea aseriunilor in modulul de management al bazei de date
Asertiunile folosite in cadrul acestui modul au folosit la verificarea parametrilor, spre exemplu:
`assert isinstance(database_name, str)` pentru a verifica tipul de date prrimit(care trebuie sa fie string) si `assert database_name.isalnum()` (pentru a verifica daca numele dat este alfa-numeric).
Alte assert-uri folosite au avut scopul de a ne asigura ca un db sau un tabel ce urmeaza a fi modificate chiar exista pe disc ca in exemplu urmator: `assert os.path.exists(dirPath)`, sau in mod contrar ca nu exista in cazul in care este apelata o functie de creare.
In cadrul functiei de creare a unui tabel, ne asiguram ca parametrii sunt valizi verificand ca lungimea numelor coloanelor este egala cu lungimea tipurilor lor: `assert len(columns) == len(types)` dar si asigurand ca tipurile primite se incadreaza in tipurile acceptate de aplicatie: `assert types[i] in constants.VALID_COLUMN_TYPES`.
In functia de adaugare a unei coloane noi in cadrul unui tabel, ne asiguram ca acea coloana nu exista deja: `assert column_name not in columns`, iar dupa adaugarea sa, ne asiguram ca aceasta se afla acum in lista de coloane folosind aceeasi asertiune.
### Unghianu Anda
***

## 2. Utilizarea asertiunilor in operatiile pe tabele

In modului de operatii pe tabele s-au folosit asertiunile pentru a verifica daca parametrii functiilor sunt de tipul asteptat (python foloseste dynamic typing), daca exista path-urile cu care se lucreaza pe disc.

S-a folosit o asertiune pentru a verifica daca fisierul de metadate are acelasi numar de coloane cu cel de date, una pentru a verifica daca avem un operator boolean in dictionarele de filtre.
O alta verificare s-a facut pentru a vedea daca s-a sters o linie dupa operatia de delete si daca s-a adaugat o linie dupa o operatie de insert. Cand s-a folosit vreun nume de coloana de la utilizator, s-a verificat daca acel nume este si in tabelul de metadate.
### Cosmina Asofiei
***

## 3. Utilizarea asertiunilor in parser-ul de XML-uri

In parser-ul de XML-uri au fost folosite asertiuni pentru a valida ca fisierele la care se face import exista pe disc respectiv ca argumentele primite de catre functie au tipul de date necesar (cum ar fi caile fisierelor de pe disc sunt de tip string).

### Ungureanu Robert-Mihail

## 4. Utilizarea asertiunilor in codul pentru interfetele cu utilizatorul
## 4.1 Utilizarea asertiunilor in codul pentru interfata grafica

In cadrul interfetei grafice au fost folosite asertiuni, in special in functiile de callback, pentru a valida faptul ca ce a introdus utilizatorul in input-uri consta intr-o valoare valida, de exemplu faptul ca a introdus o valoare de tip string.

### Ungureanu Robert-Mihail

## 4.2 Utilizarea asertiunilor in codul pentru interfata de la linia de comanda

Am folosit asertiuni pentru asigurarea parsarii corecte. In cazul erorilor create de asertiuni in modulele apelate pentru baza de date si operatii pe tabele am prins erorile si le-am afisat utilizatorului.

### Popa Ileana
### Popa Ileana