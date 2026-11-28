## Mis juhtuks, kui viis inimest teeks seda käsitsi samasse kausta? Mida peaks automaatika tegema?

Kui viis inimest laadivad faile käsitsi samasse kausta, võivad nad üksteise muudatused üle kirjutada. Nii võivad veebilehel olla eri versioonide failid. Automaatika peaks avaldama kõik failid ühest versioonist ja lubama korraga ainult üht juurutust. 

## Mis vahe on veebiserveril ja rakendusserveril?

Veebiserver võtab vastu brauseri päringu ja saadab vastuseks näiteks HTML-faili või pildi. Kui vastuse koostamiseks on vaja käivitada rakenduse kood, saab veebiserver päringu edasi saata rakendusserverile.

Rakendusserver käivitab rakenduse koodi. Näiteks otsib see andmebaasist kasutaja märkmed ja koostab neist vastuse.

## Mis vahe on veakoodidel 404 ja 502?

**404 (Not Found)** tähendab, et server ei leidnud küsitud lehte või faili. Näiteks on pildi nimi lingis valesti kirjutatud.

**502 (Bad Gateway)** tähendab, et vaheserver ei saanud teiselt serverilt kehtivat vastust. Näiteks edastas veebiserver päringu rakendusserverile, kuid ühendus katkes enne vastuse saabumist.

## Minu deploy teekond

```mermaid
graph TD
    A[Visual Studio] --> B[GitHub]
    B --> C[GitHub Actions]
    C --> D[Automaatne deploy]
    D --> E[Veebileht]
```


