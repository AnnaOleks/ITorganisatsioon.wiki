[KOOD >>](https://github.com/AnnaOleks/ITorganisatsioon/blob/7e7dc37cff18cb0a14edca35df86179fa3377351/Oigused.py)

## Eesmärk ja kirjeldus

See projekt on privaatsuspoliitika generaator, mis võimaldab kasutajatel sisestada oma ettevõtte andmed, kontrollida e-posti aadressi kehtivust ning genereerida automaatselt JSON- ja HTML-failid, mis sisaldavad sisestatud andmeid.

**Peamised funktsioonid:**
* Kasutaja sisestab ettevõtte nime ja kontaktandmed.
* Kontrollib e-posti aadressi õigsust.
* Kogub teavet andmete kogumise, kasutamise ja säilitamise kohta.
* Küsib nõusolekut küpsiste kasutamiseks.
* Salvestab andmed JSON-faili.
* Loob HTML-dokumendi privaatsuspoliitikaga.


## Kasutamine

1. Nõuded - Selle skripti käivitamiseks on vaja:
* Python 3.x
* JSON-moodulit (kaasas Pythoniga)


2. Koodi käivitamine 
* Laadige alla või kloonige kood oma arvutisse.
* Käivitage terminalis või käsureal:
* Sisestage vastavad andmed vastavalt juhistele.
* Pärast protsessi lõppu genereeritakse JSON- ja HTML-failid.


## Väljundfailid

**privacy_template.json**
See fail sisaldab kasutaja poolt sisestatud andmeid JSON-formaadis:

**privacy_policy.html**
See fail sisaldab privaatsuspoliitika HTML-vormingus, mis põhineb kasutaja andmetel:


## Projekti eelised

* Lihtne ja kasutajasõbralik – Kasutaja sisestab andmed ning skript teeb ülejäänu.
* Automaatsus – Privaatsuspoliitika genereeritakse automaatselt.
* Kehtivuse kontroll – Kontrollitakse e-posti aadressi formaati.
* Mitme formaadi tugi – Andmeid saab kasutada nii JSON- kui ka HTML-formaadis.


## Tulevased täiustused

* Tõlke tugi – Võimalus genereerida poliitika erinevates keeltes.
* Graafiline kasutajaliides – Lihtsam kasutajaliides mitte-tehnilistele inimestele.
* Pilvesalvestus – Võimalus salvestada andmed otse pilve.
* Andmekaitse regulatsioonide täiendused – Kohandamine vastavalt GDPR-le või teistele regulatsioonidele.


## Kokkuvõte

See projekt pakub lihtsat ja tõhusat viisi privaatsuspoliitika loomiseks. Kasutajad saavad kiirelt ja lihtsalt sisestada oma andmed ning saada tulemuseks korrektses vormingus JSON- ja HTML-failid. Tulevikus on plaanis täiendada projekti uute funktsioonidega, et muuta see veelgi kasulikumaks ja paindlikumaks.
