# Organitza un viatge amb Google

**Pràctica P5.1 - Organització d'un viatge amb Google**

**Alumne/a:** Jasraj Singh

---

## FASE 1: EL CORREU

### 1. Eines de Google

| Eina | Propòsit | Públic destinatari |
|---|---|---|
| Gmail | Enviar, rebre i organitzar correus electrònics. | Estudiants i professionals. |
| Google Calendar | Organitzar esdeveniments i recordatoris. | Estudiants i treballadors. |
| Google Maps | Consultar mapes i planificar rutes. | Viatgers i conductors. |
| Google Drive | Emmagatzemar i compartir fitxers. | Estudiants i empreses. |
| Google Sheets | Crear fulls de càlcul i pressupostos. | Estudiants i professionals. |
| Google Docs | Crear i editar documents de text. | Estudiants i treballadors. |

### 2. Diferència entre IMAP i POP3

- IMAP deixa els correus al servidor i els sincronitza entre tots els dispositius.
- POP3 descarrega els correus al dispositiu i, segons la configuració, pot eliminar-los del servidor.
- IMAP és més recomanable quan utilitzem diversos dispositius.
- POP3 serveix principalment per descarregar els missatges.

### 3. Etiqueta de Gmail

S'ha creat l'etiqueta `institut` amb el color verd. També existeix l'etiqueta `promocions`.

### 4. Filtres de Gmail

| Filtre | Condició | Acció |
|---|---|---|
| 1 | El correu conté la paraula `puig`. | Aplicar l'etiqueta `institut`. |
| 2 | El correu conté la paraula `publicitat`. | Aplicar l'etiqueta `promocions` i ometre la safata d'entrada. |
| 3 | El remitent és el professor/a 1. | Marcar sempre com a important. |
| 4 | El remitent és el professor/a 2. | Marcar sempre com a important. |
| 5 | El correu conté la paraula `descompte`. | Aplicar l'etiqueta `promocions` i ometre la safata d'entrada. |

### 5. Resposta automàtica

S'ha activat la resposta automàtica de vacances amb el missatge següent:

`Estic de vacances!`

### 6. Pregunta sobre el filtre de publicitat

Si no activem l'opció «Omet la safata d'entrada», els correus amb la paraula `publicitat` continuaran apareixent a la safata d'entrada, encara que tinguin aplicada l'etiqueta `promocions`.

Per tant, és important activar aquesta opció per mantenir la safata d'entrada organitzada.

---

## FASE 2: COMPROVAR L'ACCÉS AL CORREU

### 1. Configuració IMAP, POP3 i SMTP

| Servei | Servidor | Port | Xifratge |
|---|---|---|---|
| Entrada IMAP | imap.gmail.com | 993 | SSL/TLS |
| Entrada POP3 | pop.gmail.com | 995 | SSL/TLS |
| Sortida SMTP | smtp.gmail.com | 465 o 587 | SSL/TLS o STARTTLS |

L'usuari és l'adreça completa del compte de correu.

**Estat de l'accés IMAP:** ACTIVAT (disponible; Gmail ja no permet desactivar-lo). POP està inhabilitat.

### 2. Prova entre dos comptes

S'han obert dues sessions de Gmail alhora, una amb el compte del centre i una altra amb el compte d'un company.

S'ha enviat un missatge amb la paraula `puig` a l'assumpte i ha arribat al segon compte amb l'etiqueta `institut`.

Després s'ha respost el missatge i la resposta ha tornat al primer compte.

### 3. Comprovació de les capçaleres

A l'original del missatge es comproven els tres protocols següents:

- **SPF:** comprova que el servidor que envia el correu està autoritzat pel domini.
- **DKIM:** comprova l'autenticitat i la integritat del missatge mitjançant una signatura digital.
- **DMARC:** estableix les polítiques per als missatges que no superen les comprovacions SPF o DKIM.

Les línies `Received` mostren els servidors pels quals ha passat el missatge. En aquest cas, el missatge ha sortit del servidor `mail-sor-f41.google.com` (IP 209.85.220.41) i l'ha rebut `mx.google.com`, que l'ha lliurat al compte del centre en 10 segons.

**Resultats de la comprovació:**

| Protocol | Resultat |
|---|---|
| SPF | PASS (IP 209.85.220.41) |
| DKIM | PASS (domini gmail.com) |
| DMARC | PASS |

### 4. Llista de proves del correu

| Núm. | Prova | Què espero | Resultat |
|---|---|---|---|
| 1 | Crear l'etiqueta institut. | Surt a la barra lateral. | Pendent |
| 2 | Assignar el color verd a l'etiqueta. | L'etiqueta és verda. | Pendent |
| 3 | Enviar un correu amb la paraula puig. | Té l'etiqueta institut. | Pendent |
| 4 | Enviar un correu amb la paraula publicitat. | Té l'etiqueta promocions. | Pendent |
| 5 | Mirar la safata d'entrada. | El correu de publicitat no hi surt. | Pendent |
| 6 | Enviar un correu des del professor/a 1. | Surt marcat com a important. | Pendent |
| 7 | Enviar un correu des del professor/a 2. | Surt marcat com a important. | Pendent |
| 8 | Enviar un correu al compte amb vacances. | Arriba la resposta automàtica. | Pendent |
| 9 | Enviar un correu entre dos comptes. | Arriba amb l'etiqueta correcta. | Pendent |
| 10 | Respondre el correu i obrir l'original. | Torna la resposta i es veuen SPF, DKIM i DMARC. | Pendent |

---

## FASE 3: EL VIATGE

### 1. Organització de la ruta amb Google Maps

El país escollit és Itàlia.

El viatge dura set dies i inclou les ciutats de Roma, Florència i Venècia, amb anada i tornada a Barcelona.

| Dia | Ciutat | Activitats |
|---|---|---|
| 1 | Roma | Arribada des de Barcelona i visita al centre històric. |
| 2 | Roma | Visita al Colosseu i al Fòrum Romà. |
| 3 | Roma | Visita al Vaticà. |
| 4 | Florència | Trasllat en tren des de Roma i visita al centre històric. |
| 5 | Florència | Visita a museus i monuments. |
| 6 | Venècia | Trasllat en tren des de Florència i visita als canals. |
| 7 | Venècia | Última visita i tornada a Barcelona. |

**Enllaç de Google Maps:** [Obrir la ruta](https://maps.app.goo.gl/ozQDQif4zX4ms2tU6)

### 2. Pressupost amb Google Sheets

El pressupost màxim disponible és de 1.500 €.

| Concepte | Import |
|---|---:|
| Transport | 270 € |
| Allotjament | 510 € |
| Menjar | 245 € |
| TOTAL | 1.025 € |

Fórmula del total (cel·la B5):

```
=SUM(B2:B4)
```

Fórmula IF:

```
=IF(B5<=1500; "Dins del pressupost"; "T'has passat")
```

La funció IF té tres parts:

1. Una condició que s'ha de comprovar.
2. El resultat si la condició és certa.
3. El resultat si la condició és falsa.

En aquest cas, comprova si les despeses són inferiors o iguals a 1.500 €.

- Si no superen els 1.500 €, mostra «Dins del pressupost».
- Si superen els 1.500 €, mostra «T'has passat».

### 3. Compartició del full de càlcul

El full de càlcul està compartit amb el professorat amb el permís de visualització.

**Enllaç de Google Sheets:** [Obrir el full de càlcul](https://docs.google.com/spreadsheets/d/1EruFahmeHB2nXDsFESwmaOJcPu1oVchlv6N9TM1T0z8/edit?usp=sharing)

### 4. Creació del calendari

Nom del calendari: `CALENDARI_JASRAJ_SINGH`

Data d'inici: 09/05/2027  
Data de finalització: 22/05/2027

| Dia | Data | Esdeveniment | Lloc | Descripció |
|---|---|---|---|---|
| 1 | 09/05 | Arribada i visita turística | Roma | Vol des de Barcelona, hotel i passeig pel centre. |
| 2 | 10/05 | Visita al Colosseu | Roma | Colosseu i Fòrum Romà amb entrada reservada. |
| 3 | 11/05 | Visita al Vaticà | Roma | Basílica de Sant Pere i museus. |
| 4 | 12/05 | Trastevere i Panteó | Roma | Passeig pel barri de Trastevere i visita al Panteó. |
| 5 | 13/05 | Fontana di Trevi | Roma | Fontana di Trevi i Plaça d'Espanya. |
| 6 | 14/05 | Excursió a Tívoli | Roma | Villa d'Este i Villa Adriana. |
| 7 | 15/05 | Trasllat i visita turística | Florència | Trasllat des de Roma i centre històric. |
| 8 | 16/05 | Galeria dels Uffizi | Florència | Visita al museu amb entrada reservada. |
| 9 | 17/05 | Duomo i Ponte Vecchio | Florència | Catedral i passeig pel Ponte Vecchio. |
| 10 | 18/05 | Excursió a Pisa | Florència | Torre de Pisa i centre històric. |
| 11 | 19/05 | Trasllat i visita als canals | Venècia | Trasllat des de Florència i passeig pels canals. |
| 12 | 20/05 | Plaça de Sant Marc | Venècia | Basílica i Palau Ducal. |
| 13 | 21/05 | Illes de Murano i Burano | Venècia | Excursió en vaporetto. |
| 14 | 22/05 | Tornada a Barcelona | Venècia | Última visita i vol de tornada. |


### 5. Prestacions de Google Calendar

S'han demostrat les prestacions següents:

- Esdeveniment repetit amb una data de finalització.
- Convidat que respon a un esdeveniment.
- Recordatori creat i comprovat.
- Llista de tasques amb les reserves i les dates límit.
- Calendari compartit amb un company perquè pugui veure tots els detalls.

---

## FASE 4: PERMISOS I PROVES

### 1. Comprovació dels permisos

| Recurs | Qui hi té accés | Permís |
|---|---|---|
| Full de càlcul | Professorat | Veure |
| Calendari | Company/a | Veure tots els detalls |

S'han retirat els permisos que no eren necessaris.

### 2. Verificació en dues passes

La verificació en dues passes està activada al compte de Google. Aquesta funció afegeix una capa extra de seguretat al compte.

### 3. Llista de proves del calendari

| Núm. | Prova | Resultat |
|---|---|---|
| 1 | Comprovar que el calendari està creat. | Pendent |
| 2 | Comprovar que el nom del calendari és correcte. | Pendent |
| 3 | Comprovar la data d'inici i de finalització. | Pendent |
| 4 | Comprovar que hi ha un esdeveniment per cada dia. | Pendent |
| 5 | Comprovar que els esdeveniments tenen lloc i descripció. | Pendent |
| 6 | Comprovar que l'esdeveniment repetit té una data de finalització. | Pendent |
| 7 | Comprovar que el convidat ha respost. | Pendent |
| 8 | Comprovar que el recordatori funciona. | Pendent |
| 9 | Comprovar que les tasques tenen dates límit. | Pendent |
| 10 | Comprovar els permisos del company i l'accés al calendari. | Pendent |
| 11 | Comprovar que la ruta té 7 dies i torna a Barcelona. | Pendent |

---

## COMPARTICIÓ I PRIVACITAT

### Diferència entre compartir amb un enllaç i compartir amb persones concretes

Compartir amb qualsevol persona que tingui l'enllaç permet que qualsevol usuari que disposi de l'enllaç pugui accedir al document segons els permisos establerts.

Compartir amb persones concretes limita l'accés als usuaris que han estat autoritzats expressament.

He escollit compartir amb persones concretes perquè ofereix més privacitat i control sobre qui pot consultar la informació.

---

## CAPTURES DE PANTALLA

Totes les captures mostren l'escriptori complet, sense retallar.

### Fase 1: El correu

<img width="1917" height="1137" alt="f1-etiqueta png " src="https://github.com/user-attachments/assets/5775bc15-5192-43af-a352-cf9ebcd08533" />



<img width="1916" height="1142" alt="f1-filtres" src="https://github.com/user-attachments/assets/5bb99b25-0a6d-4ef8-98f0-a6e40aec7235" />



<img width="1916" height="1140" alt="f1-vacances" src="https://github.com/user-attachments/assets/4061e15b-befd-43e5-9679-ba7fd4c54751" />


### Fase 2: Comprovar l'accés

<img width="1917" height="1197" alt="f2-imap" src="https://github.com/user-attachments/assets/ea6c6543-d186-43e3-9558-256efe2f7d78" />

<img width="1817" height="1045" alt="enviats" src="https://github.com/user-attachments/assets/00415406-d30f-40fd-b91a-9526fe2e48c7" />

<img width="1900" height="1137" alt="f2-rebut" src="https://github.com/user-attachments/assets/8dc134b8-2183-4e2b-85fc-5c23cfba1a26" />


<img width="1917" height="1140" alt="resposta" src="https://github.com/user-attachments/assets/381235c4-d04d-4ca4-a33c-d8f8dc2b160f" />

<img width="1911" height="1136" alt="f2-capcaleres" src="https://github.com/user-attachments/assets/157df41b-da8f-4b0b-b41b-157d7948d118" />


### Fase 3: El viatge



<img width="1917" height="1197" alt="f2-imap" src="https://github.com/user-attachments/assets/f5b71c7f-10c1-48a9-9f47-0fd51039b56c" />


<img width="1917" height="1197" alt="f3-sheets" src="https://github.com/user-attachments/assets/e19ab77c-3f84-4674-a692-b0c173b74fc0" />


<img width="1917" height="1197" alt="f4-permisos-full" src="https://github.com/user-attachments/assets/62732fe3-b854-4332-87f4-59b760dda41e" />



<img width="1917" height="1197" alt="f3-calendari-creat" src="https://github.com/user-attachments/assets/e80c735c-a4df-4db4-9361-b8396bc8d0a5" />


### Fase 4: Permisos i proves

![Permisos](captures/f4-permisos.png)
![Verificació en dues passes](captures/f4-2fa.png)

---

## CONCLUSIÓ

Aquesta pràctica m'ha permès aprendre a utilitzar diferents eines de Google per organitzar un viatge de set dies.

He après a configurar Gmail, crear etiquetes i filtres, comprovar l'accés al correu electrònic, organitzar un calendari compartit, planificar una ruta amb Google Maps i calcular un pressupost amb Google Sheets.

També he après la importància de gestionar correctament els permisos i protegir la informació personal.

Aquestes eines permeten organitzar un viatge de manera més eficient, ordenada i segura.
