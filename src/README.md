Moldoveanu Catalin Cristian 331CC

1 Descriere Generala si Obiective

In aceasta tema am realizat o implementare a protocolului CHORD folosind biblioteca MPI pentru comunicarea intre procese. Scopul principal a fost simularea unui sistem distribuit de tip peer to peer structurat in care cautarea resurselor se realizeaza eficient. Fiecare proces din cadrul programului ruleaza independent si simuleaza comportamentul unui nod dintr-un inel CHORD.

Obiectivul fundamental al implementarii a fost atingerea unei complexitati de rutare logaritmice. Acest lucru a fost posibil prin utilizarea tabelei de degete numita Finger Table care permite nodurilor sa sara peste portiuni mari din inelul de identificatori pentru a ajunge rapid la destinatie. De asemenea un accent major a fost pus pe scalabilitatea solutiei. Am optimizat codul pentru a rula corect si eficient chiar si in scenarii cu mii de noduri si milioane de chei posibile eliminand problemele de blocaj sau timeout care apar frecvent in sistemele distribuite masive.

2 Arhitectura Sistemului si Structurile de Date

Sistemul este compus dintr-un numar de procese MPI egal cu variabila world size. Desi protocolul CHORD original este dinamic si permite intrarea sau iesirea nodurilor in aceasta tema am implementat varianta statica unde topologia este cunoscuta de la inceput.

Fiecare nod primeste la initializare un ID unic citit din fisierul de intrare. Pentru a construi inelul logic toate procesele participa la o operatie colectiva de tip MPI Allgather prin care colecteaza lista completa a ID-urilor active din sistem. Aceasta lista este apoi sortata local de fiecare proces. Pe baza listei sortate fiecare nod isi determina succesorul adica primul nod cu ID mai mare in sens circular si predecesorul.

O decizie critica de design a fost alegerea dimensiunii spatiului de chei. Am setat constanta M la valoarea 31. Aceasta alegere permite existenta cheilor in intervalul de la 0 pana la 2 la puterea 31. Aceasta valoare a fost necesara deoarece testele de scalabilitate folosesc ID-uri foarte mari care depaseau limitele unei reprezentari pe 4 sau 5 biti. Toate calculele de distanta si verificarile de interval sunt realizate folosind aritmetica modulo 2 la puterea 31.

3 Implementarea Rutarii si Finger Table

Elementul central care asigura performanta algoritmului este Finger Table. Fara aceasta structura cautarea ar fi liniara si ineficienta.

Functia de construire a tabelei build finger table populeaza pentru fiecare nod un vector de 31 de intrari. Intrarea de pe pozitia i din tabela indica spre nodul responsabil pentru cheia aflata la distanta 2 la puterea i fata de nodul curent. Deoarece cunoastem topologia globala determinarea nodului pentru fiecare intrare in tabela se face printr-o cautare liniara simpla in lista sortata a nodurilor.

Algoritmul de rutare propriu zisa este implementat in functia closest preceding finger. Aceasta functie este esentiala pentru salturile logaritmice. Algoritmul parcurge tabela de la indexul cel mai mare catre zero. Pentru fiecare intrare se verifica daca nodul respectiv se afla strict in intervalul circular dintre nodul curent si cheia cautata. Primul nod gasit care satisface aceasta conditie este returnat ca fiind urmatorul pas in rutare. Aceasta strategie garanteaza ca la fiecare pas distanta pana la destinatie se reduce semnificativ asigurand convergența rapida catre nodul responsabil.

4 Protocolul de Comunicare si Tipuri de Mesaje

Aplicatia foloseste un model de comunicare bazat pe mesaje asincrone definite prin structura LookupMsg. Am definit si utilizat mai multe tipuri de etichete sau taguri pentru a diferentia scopul mesajelor.

Primul tip este TAG LOOKUP REQ care reprezinta o cerere de cautare aflata in tranzit. Cand un nod primeste acest mesaj verifica intai daca este responsabil pentru cheie sau daca succesorul sau este responsabil. Daca succesorul este responsabil nodul trimite raspunsul final. Daca nu este responsabil calculeaza urmatorul nod folosind Finger Table si trimite cererea mai departe.

Al doilea tip este TAG LOOKUP REP care reprezinta raspunsul final. Acest mesaj este trimis direct de la nodul care a gasit resursa catre nodul care a initiat cautarea. Initiatorul afiseaza calea parcursa si marcheaza cererea ca fiind completata.

Al treilea tip include TAG DONE si TAG TERMINATE. Aceste mesaje sunt mesaje de control folosite pentru a opri executia programului intr-un mod controlat si sincronizat.

5 Optimizari Critice pentru Scalabilitate

In timpul dezvoltarii am intampinat probleme majore de performanta si blocaje la testele cu un numar mare de noduri cum ar fi testele 6 7 si 8. Pentru a remedia aceste probleme si a obtine punctajul maxim am implementat o serie de optimizari esentiale.

Prima optimizare a vizat eliminarea blocajului la initiere. Initial nodurile isi trimiteau propriile cereri de lookup prin MPI Send catre ele insele. In cazul unui numar mare de cereri bufferul intern MPI se umplea inainte ca procesul sa ajunga la apelul de receptie cauzand un deadlock. Am modificat logica astfel incat cererile generate local sa fie procesate direct prin apelarea functiei de manipulare a cererilor fara a mai trece prin stiva de retea MPI pentru primul pas.

A doua optimizare majora a fost implementarea unei terminari centralizate de tip Master Worker. La testele masive am observat un fenomen de saturare a retelei la finalul executiei. Daca fiecare nod trimitea mesaje de terminare catre toate celelalte noduri rezultau sute de mii de mesaje injectate simultan in retea ceea ce ducea la timeout. Am implementat un protocol unde nodurile trimit un singur mesaj de terminare catre procesul cu rank 0. Acesta actioneaza ca un coordonator si contorizeaza numarul de noduri finalizate. Cand toate nodurile au terminat coordonatorul trimite un mesaj de oprire catre toate procesele. Aceasta abordare a redus drastic traficul si a eliminat blocajele.

A treia optimizare a fost legata de gestionarea memoriei. Pentru a suporta un spatiu de chei mare fara a aloca vectori statici imensi am eliminat vectorii de mapare inversa care ar fi ocupat prea multa memorie. Conversia din ID in Rank se face printr-o cautare liniara care este foarte rapida pentru numarul maxim de noduri permis in tema.

6 Concluzii

Tema implementata respecta cu strictete cerintele protocolului CHORD si demonstreaza o intelegere profunda a sistemelor distribuite. Utilizarea corecta a tabelei de degete asigura eficienta cautarii fapt demonstrat de numarul redus de pasi necesari pentru a gasi o cheie in outputul testelor.

Optimizarile aduse protocolului de terminare si fluxului de mesaje garanteaza ca solutia este robusta si scalabila ruland corect chiar si in scenarii complexe cu mii de noduri. Programul gestioneaza corect resursele si evita penalizarile legate de rutare liniara sau blocaje. Implementarea este completa si acopera toate aspectele functionale cerute.
