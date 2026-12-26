# StockNoir

Aplicație de stoc pentru restaurant, gândită pentru bucătărie și bar: vezi valoarea stocului, stocul mic, pierderile și comparația Bucătărie vs Bar dintr-o privire.

*Restaurant stock app for kitchen and bar: stock value, low stock, losses and a Kitchen vs Bar comparison at a glance.*

## Ce face / What it does

- **Scanare cod de bare cu recunoaștere automată** — scanezi cu camera sau tastezi codul; produsul existent crește cu +1, produsul nou e căutat în baza deschisă [Open Food Facts](https://world.openfoodfacts.org) și adăugat direct în stoc, cu nume și poză. Formularul manual apare doar pentru coduri necunoscute peste tot, o singură dată.
- **Dashboard** — valoare stoc (£), stoc mic, pierderi pe 90 de zile și luna aceasta, tabel Bucătărie vs Bar cu rating, alerte de stoc și expirare.
- **Stoc** — listă produse, adăugare/editare/ștergere, cantitate +/−.
- **Recepție** — intrare marfă prin scanare sau manual, cu istoric.
- **Inventar** — numără cantitățile reale și vezi lista de comandă pentru stoc mic.
- **Pierderi** — înregistrezi pierderea cu motiv (expirat, alterat, spart, waste…), valoarea se calculează automat.
- **Rapoarte** — rezumat pe departament și export CSV.
- **RO / EN** — interfață bilingvă, comutabil din antet.

## Cum se folosește / How to use

Deschide `index.html` în browser (telefon sau laptop). Nu are nevoie de server sau cont.

Datele se salvează **local, în browserul dispozitivului** (`localStorage`). Nu se trimit nicăieri, în afară de căutarea codului de bare necunoscut în Open Food Facts. Pentru sincronizare între dispozitive ar fi nevoie de un backend (ex. Supabase) — pas ulterior.

Camera pentru scanare cere HTTPS sau localhost (regula browserului). Pe iPhone/Safari scanarea folosește biblioteca ZXing ca rezervă; tastarea manuală a codului merge mereu.

## Tehnic / Technical

Un singur fișier `index.html`, fără build. Singura dependență externă este ZXing (CDN) pentru scanarea pe Safari, plus API-ul public Open Food Facts pentru recunoașterea produselor noi.

---

Construit pas cu pas, cu fapte verificate. / Built step by step.
