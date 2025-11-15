### \### 🏫 Student Grade Manager

### 

### Gestione studenti, pagelle e voti — Python + JSON + Pandas

### 

### Questo progetto è un esercizio strutturato per imparare a gestire dati complessi in Python utilizzando:

### 

### Classi e OOP

### 

### Serializzazione JSON

### 

### Lettura da Excel con Pandas

### 

### Operazioni di filtro, ordinamento e statistiche

### 

### Il programma consente di creare studenti, assegnare voti, salvare tutto su file e interrogare i dati in varie modalità.

### 

### \### 📌 Funzionalità

### 

### Il programma permette tre modalità operative:

### 

* ### \[1] Creazione sincrona studenti + voti

### 

* ### Crei uno studente

### 

* ### Inserisci i voti delle 4 materie

### 

* ### Salvi tutto in un file JSON (uno per riga)

### 

### Puoi richiedere:

### 

* ### Pagella dello studente più grande / più piccolo

### 

* ### Pagelle di una specifica classe

### 

* ### Top/Flop 3 studenti per media voti

### 

* ### \[2] Creazione asincrona

### 

* ### Crei gli studenti in un primo momento

### 

* ### Assegni i voti successivamente

### 

* ### Stesse funzionalità di interrogazione della modalità 1

### 

* ### \[3] Import da Excel

### 

* ### Legge un file .xlsx con le colonne:

### 

* ### nome | età | classe | VotoInglese | VotoItaliano | VotoMatematica | VotoFisica

### 

### 

* ### Importa tutto nel JSON con il formato standard, poi  permette:

### 

* ### Studente più grande/piccolo

### 

* ### Studenti di una classe

### 

* ### Top/Flop 3 studenti per media

### 

### \### 📂 Struttura del file JSON

### 

### Ogni riga del file contiene un oggetto JSON con questo formato tipo :

### 

### {

### &nbsp; "id": 1,

### &nbsp; "nome": "Mario Rossi",

### &nbsp; "eta": 18,

### &nbsp; "classe": "5D",

### &nbsp; "pagella": {

### &nbsp;   "studente\_id": 1,

### &nbsp;   "valutazioni": \[

### &nbsp;     { "id": 1, "materia": "Italiano", "voto": 8 },

### &nbsp;     { "id": 2, "materia": "Inglese", "voto": 7 },

### &nbsp;     { "id": 3, "materia": "Matematica", "voto": 9 },

### &nbsp;     { "id": 4, "materia": "Fisica", "voto": 6 }

### &nbsp;   ],

### &nbsp;   "media": 7.5

### &nbsp; }

### }

### 

### 

### \### 📥 Input: Creazione Studente

### 

### Esempio interazione:

### 

* ### Premi 1 per creare uno studente e i voti

### → Nome: Mario

### → Età: 17

### → Classe: 4B

### Dati corretti? \[s/n] s

### 

### 

### Poi inserimento voti:

### 

### Voto Italiano: 8

### Voto Inglese: 7

### Voto Matematica: 6

### Voto Fisica: 9

### 

### \### 🔧 Requisiti

### Python 3.10+

### pandas

### Json

### 

### 🗂 Struttura progetto consigliata

### /student-grade-manager

### │── main.py

### │

### │── studente.py

### │── pagella.py

### │── valutazione.py

### │

### │── dati.json

### │ 

### │── README.md

### 

### 

