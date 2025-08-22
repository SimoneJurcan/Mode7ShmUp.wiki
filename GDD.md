**Starfall: Earth Defense**

**Datum:** 18.08.2025  

**Članovi tima:**

Simone Jurcan

**2\. Sadržaj**

Ovaj dokument pruža pregled igre _Starfall: Earth Defense_. Opisuje koncept igre, mehanike igranja, vizualni i zvučni identitet, tehničke aspekte te plan razvoja. Dokument služi kao referenca za sve faze izrade igre.

**3\. Sažetak**

**Koncept igre:**  
_Starfall: Earth Defense_ je _Mode7 shoot ’em up_ igra u kojoj igrač preuzima ulogu pilota koji brani Zemlju od nadolazeće vanzemaljske invazije. Igra koristi pseudo-3D Mode7 projekciju kako bi stvorila retro atmosferu i osjećaj dubine.

**Jedinstvenost:**

- Kombinacija retro grafičkog stila i modernih mehanika progresije.
- Boss bitke svakih 5 valova.
- Pick-up sustav koji omogućuje privremene buffove (štit, ubrzana paljba, heal).
- Dinamičan sustav težine, neprijatelji postaju brži i otporniji kako valovi napreduju.

**Ciljna publika:**

- Ljubitelji retro arkadnih shoot ’em up igara (npr. _Space Harrier_, _Star Fox_, _After Burner_).
- Casual igrači koji žele brzu i izazovnu arkadnu akciju.

**4\. Igranje**

**Osnovne mehanike:**

- Kretanje igrača pomoću tipki **WASD/strelica**.
- Pucanje pomoću tipke **SPACE**.
- Tri vrste oružja:
  - **Revolver**
  - **Shotgun**
  - **Machine gun**
- Pick-up sustav:
  - **Health** (obnavlja HP).
  - **Shield** (štiti igrača od napada na određeno vrijeme).
  - **Fire Rate buff** (povećava brzinu pucanja).

**Valovi i progresija:**

- Svaki val ima sve više neprijatelja i sve teže tipove (obični, brzi, tenk).
- Svakih 5 valova pojavljuje se boss.
- Bossevi:
  - **Boss 1 (val 5, 15, 25...)** – masivan sa sporim, snažnim napadima.
  - **Boss 2 (val 10, 20, 30...)** – agilniji boss.

**Izazovi i nagrade:**

- Preživjeti što više valova.
- Skupljanjem pick-upova igrač balansira rizik i nagradu.
- Svaka boss bitka pruža veći izazov.

**Sučelje (UI/UX):**

- Minimalistički HUD: HP, trenutni val, ikona trenutnog oružja.
- Heat bar za machine gun.
- Buff barovi za shield i fire rate.

**5\. Priča i okružje**

**Narativ:**  
Zemlja je pod napadom misteriozne flote vanzemaljaca. Igrač je posljednja linija obrane i mora preživjeti što više valova invazije, uništavajući neprijateljske valove i njihove komandante (bosseve).

**Okružje:**

- Igra se odvija u svemiru iznad planeta.
- Parallax pozadina: svemir + površina planete.
- Efekti čestica (eksplozije, projektili, pick-up sjaj).

**6\. Vizuali**

**Vizualni stil:**

- Retro pikselizirana grafika + Mode7 pseudo-3D projekcija.
- Inspiracija: _Space Harrier_, _Star Fox (SNES)_.

**Dizajn likova i objekata:**

- Neprijatelji: male letjelice, brzi izviđači, tenk neprijatelji.
- Bossovi: ogromne letjelice.
- Pick-upovi: sjajne kuglice u različitim bojama (crvena – health, plava – shield, narančasta – fire rate).

**7\. Zvuk i glazba**

**Glazba:**

- Pozadinska glazba: energična synthwave/retro elektro traka koja svira u petlji.

**SFX:**

- Revolver: _revolver.ogg_
- Shotgun: _shotgun.ogg_
- Machine gun: _minigun.ogg_
- Pogodak neprijatelja: _enemy_damaged.ogg_
- Pogodak igrača: _player_damaged.ogg_

**8\. Tehnički opis**

**Stroj igre:**

- _Pygame_ (Python) – 2D engine s Mode7 projekcijom.

**Platforme:**

- PC (Windows, Linux, macOS).

**Sustavski zahtjevi:**

- Python 3.10+
- Pygame 2.0+
- Minimalni hardverski zahtjevi.

**9\. Plan razvoja**

| **Dan** | **Aktivnosti** |
| --- | --- |
| 1   | Definicija koncepta, izrada osnovnog prototipa (kretanje + pucanje). |
| 2   | Implementacija neprijatelja i valova. |
| 3   | Dodavanje pick-upova i HUD elemenata. |
| 4   | Boss borbe i progresija težine. |
| 5   | Efekti čestica i vizualni polish. |
| 6   | Dodavanje glazbe i zvučnih efekata. |
| 7   | Playtesting i balansiranje težine. |
| 8   | Završna prezentacija i dokumentacija. |

**10\. Izlazi projekta**

- Igra (_Starfall: Earth Defense_) u .exe obliku (buildana pomoću PyInstaller-a).
- GitHub repozitorij: dokumentacija, izvorni kod i resursi igre.
- Prezentacija: završno izlaganje s demonstracijom igre.
- GDD dokument: detaljna dokumentacija igre.

**11\. Odgovornosti**

**Simone Jurcan** – programer, dizajner i tester.

- Programiranje gameplay mehanika (kretanje, pucanje, neprijatelji).
- Implementacija HUD-a i pick-up sustava.
- Dizajn vizuala i balansa valova.
- Dodavanje zvučnih efekata i glazbe.
- Testiranje i balansiranje težine igre.

**12\. Dodaci**

**Reference:**

- Inspiracija: _Space Harrier_, _Star Fox (SNES)_, _After Burner_.
- Tehnologija: Python, Pygame.