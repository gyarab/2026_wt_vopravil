# Reakční hra

**Autor:** Vojtěch Vopravil

## 1. Herní logika

Jak se hra hraje:

- **Co je na začátku na herní ploše:** Na herní ploše se nachází interaktivní box s výzvou ke spuštění hry a přehledový panel pro sledování statistik.
- **Co hráč dělá (kliká, otáčí, vybírá …):** Hráč klikne na tlačítko Start, pozorně sleduje herní plochu a ihned po jejím rozsvícení zelenou barvou na ni co nejrychleji klikne.
- **Co se stane po jeho akci:** Po spuštění běží náhodná časová prodleva. Pokud hráč klikne příliš brzy (ještě na červenou), hra jej upozorní na chybu; po kliknutí na zelenou plochu se přesně spočítá reakční doba.
- **Co se počítá (tahy, skóre, čas …):** Počítá se čas reakce v milisekundách, celkový počet odehraných kol, průměrný čas reakce a nejlepší (nejnižší) dosažený čas.
- **Kdy hra končí a co se pak zobrazí:** Kolo končí po úspěšném kliknutí na zelenou plochu a na obrazovce se přehledně vypíše dosažený čas v milisekundách i slovní hodnocení rychlosti.
- **Co udělá tlačítko Nová hra:** Tlačítko *Další kolo* připraví plochu na další pokus se zachováním statistik, zatímco tlačítko *Nová hra (Reset)* vynuluje všechny dosavadní statistiky a vrátí hru do výchozího stavu.

## 2. Uživatelské rozhraní

Rozložení prvků na stránce a jejich responzivní chování:

- **Desktop:** Stránka obsahuje horní navigační lištu (navbar), úvodní hero sekci, hlavní hrací sekci s interaktivním boxem a přehledem statistik, sekci s pravidly hry a patičku.
- **Mobil:** Horní navbar se na menších displejích sbalí do rozbalovacího hamburger menu a rozvržení herního boxu i statistických karet se poskládá pod sebe na užší displej bez vodorovného posuvníku.

### Wireframe – desktop
![Wireframe desktop](img/wireframe-desktop.jpg)

### Wireframe – mobil
![Wireframe mobil](img/wireframe-mobil.jpg)

## 3. Assets

Obrázky jsou uloženy ve složce `img/`.

| Soubor | Co to je |
| :--- | :--- |
| `img/wireframe-desktop.jpg` | Drátěný model (wireframe) rozložení stránky pro desktop |
| `img/wireframe-mobil.jpg` | Drátěný model (wireframe) responzivního rozložení pro mobil |
