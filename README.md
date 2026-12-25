# 360Measure

**Épületfelmérés 360°-os panorámafotókból, a böngészőben.**

### ▶ [A 360Measure megnyitása](https://luftaffe750.github.io/360Measure/)

Chrome vagy Edge ajánlott, telepíteni nem kell.

A 360Measure-ben a panorámafotón kattintva mérhetsz, és felépítheted a helyiségek méretarányos modelljét. Ebből alaprajz, 3D nézet, virtuális bejárás és adatexport készül. A projekt a saját gépeden marad: a program nem tölt fel fotót vagy mérési adatot.

![A mintalakás 3D nézete](kepek/3d-nezet.jpg)

> **Tesztverzió (0.1.0).** Fontos méretet mindig mérj le a helyszínen is.

## Mire jó?

- **Gyors helyszíni felmérés:** helyiségenként egy-két panorámafotó és a kamera magassága elég az induláshoz.
- **Utólagos mérés:** ami a fotón látszik, azt később, az irodában is lemérheted.
- **Meglévő állapot rögzítése:** alaprajz, nyílászárók, radiátorok, szerelvények és hibák egy helyen.
- **Továbbtervezés:** az alaprajz DXF-ben, a területek és elemek CSV-ben vihetők tovább.

**Hogyan működik?** A panoráma minden képpontja egy irányt jelöl a kamerából. A kamera magasságából, vagy egy ismert hosszból, a program kiszámolja, hol van a kattintott pont a padlón, a falon vagy a mennyezeten.

## Funkciók

### Mérés és modellezés a fotón

![Mérés és helyiségmodell a panorámán](kepek/panorama.jpg)

- Távolság-, lánc-, terület- és függőleges mérés
- Dőléskorrekció, méretarány kameramagasságból vagy ismert hosszból
- Helyiség rajzolása tetszőleges sokszögként, ferde mennyezettel is
- Ajtók, ablakok, radiátorok, konnektorok, lámpák, anemosztátok és más objektumok
- Fal-, padló- és födémtípusok, kiterített felületfotó (ortofotó)
- Hibajelölő pontok kategóriával, súlyossággal és képpel
- Ellenőrzés kézzel mért kontrollméretekkel

### 2D alaprajz

![Alaprajz méretláncokkal](kepek/alaprajz.jpg)

- Helyiségek összeillesztése a közös ajtóknál, több szinten is
- Falvastagság, méretláncok, területek, északjel
- Export méretarányosan SVG-be és PDF-be, valamint DXF-be

### 3D nézet

- Forgatható modell: drótváz, tömegmodell, felületekkel vagy textúrával
- Metszés állítható magasságban, napállás, lágy árnyékok, képmentés
- A 360-as jelre duplán kattintva megnyílik az ott készült panoráma

### Virtuális bejárás

![Átlépés a szomszéd helyiségbe](kepek/bejaras.jpg)

- Átlépés az ajtókon át, kattintással
- Az elemek adatai és méretei bejárás közben is megnézhetők
- Ugyanonnan, más időpontban készült fotók összehasonlítása: rávetítés, elválasztó vagy két ablak

### Export és mentés

- CSV a helyiségekről, elemekről és hibákról, magyar Excelhez igazítva
- Nyomtatható felmérési jelentés
- Automatikus mentés, visszatölthető korábbi verziók

## Kipróbálás

1. Töltsd le a [mintaprojektet](minta-projekt-lakas.zip), és csomagold ki.
2. Nyisd meg a 360Measure-t **Chrome-ban vagy Edge-ben**.
3. Kattints a **Megnyitás** gombra, válaszd ki a `minta-projekt-lakas` mappát, és engedélyezd a hozzáférést.

Saját felméréshez 2:1 arányú (equirektanguláris) JPG vagy PNG panoráma kell. Firefoxban és Safariban a projekt `.zip` fájlként nyitható meg és menthető.

## Ismert korlátok

- A 3D nézetben csak olyan helyiség falai látszanak, amelynek mennyezete is van; az ajtólapok nem látszanak.
- IFC-export és 3D bútorok még nincsenek.

## Licenc

A programnak még nincs felhasználási licence, minden jog fenntartva. A beépített nyílt forrású összetevők licencei: [HARMADIK-FELEK-LICENCEI.txt](HARMADIK-FELEK-LICENCEI.txt).

---

*A képeken számítógéppel készített mintalakás látható, nem valódi felmérés.*
