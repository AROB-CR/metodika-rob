# Základní principy a pojmy radiotechniky 
**Pavel Kolský, Tomáš Hamouz**

Radiotechnika je obor elektrotechniky, zabývající se způsobem, jak přenášet informace (zvuk, obraz, data) prostorem pomocí elektromagnetických vln. 

## Základní pojmy

- **Elektromagnetická vlna** -- základní nosič informací. Jde o vlnění skládající se z kmitajícího elektrického a magnetického pole, které se šíří prostorem rychlostí světla.
- **Amplituda** -- maximální hodnota periodicky měnící se veličiny. V elektrotechnice se dá nejčastěji setkat s amplitudou v jednotkách proudu (v Ampérech) či v jednotkách napětí (ve Voltech).
- **Frekvence (f)** -- udává, kolikrát za sekundu vlna „kmitne“. Měří se v hertzech (Hz). Jako rádiové vlny se obvykle označují frekvence od cca 30 Hz do 300 GHz.
- **Perioda** -- doba, za kterou proběhne jeden celý kmit (cyklus) vlny. Základní jednotkou je sekunda (s). Mezi frekvencí a periodou platí vztah \\(f= \frac{1}{T} \\).
- **Vlnová délka (λ)** -- fyzická vzdálenost mezi dvěma vrcholy jedné vlny. Vlnová délka je nepřímo úměrná frekvenci, tj. čím vyšší frekvence, tím kratší vlnová délka. Základní jednotkou je metr (m).
- **Frekvenční pásma** -- frekvence se dělí do takzvaných frekvenčních pásem. Závody v ROB probíhají na osmdesátce v pásmu krátkých vln (80m, 3,5 MHz) a na dvoumetru v pásmu velmi krátkých vln (2m, 145 MHz).
- **Analogový signál** -- signál, který přenáší informace ve spojitém čase (tj například zvuk). V ROB se používá pouze analogový přenos.
- **Digitální signál** -- signál, přenášející informace pomocí diskrétních hodnot (například pomocí bitů).
- **Modulace** -- samotná radiová vlna je jen prázdný nosič. Aby se přes ní dal přenést zvuk nebo data, je nutné ji upravit (modulovat).
- **Modulační signál** -- signál, který obsahuje samotnou informaci, na jeho základě je upravovaná nosná vlna.
- **Nosná vlna** -- vlna, která je určena k přenosu dané informace. Má lepší charakteristiky pro přenos než samotný signál (pevně danou frekvenci atd).
- **Impedance** -- komplexní veličina elektrického odporu (tj. odpor vyjádřen jako komplexní číslo). Pro ideální vyzařování je potřeba, aby všechny součásti radiového systému (vysílač, vedení, anténa atd.) měly stejnou charakteristickou impedanci.

![Základní vlastnosti vlny.](../../img/technologie_zaklady_vlna.svg)
*Základní vlastnosti vlny.*


### Druhy modulací
Modulací jako takových existuje velké množství, pro účely zjednodušení zde stačí popsat pouze tři základní.
- **CW modulace** (z anglického CW = continuous wave), je přenos informace pouze zapínáním a vypínáním nosné vlny. Různě dlouhou dobou vypnutí se tvoří čárky a tečky. Tímto způsobem je modulovaná vlna na osmdesátce.
- **Amplitudová modulace (AM)** -- v závislosti na změně modulačního signálu se mění amplituda nosného signálu. Takto je modulován signál na dvoumetru.
- **Frekvenční modulace (FM)** -- v závislosti na změně modulačního signálu se mění frekvence nosného signálu. Je použita u klasického FM rádia.

## Příjímání a vysílání signálu
Základní princip fungování vysílače a přijímače je popsán na následujícím obrázku:
1. Do vysílače vstupuje signál a přes vstupní obvody je upraven (obvykle zesílen a filtrován).
2. Modulátor upravuje nosnou vlnu na základě vstupního signálu. Modulovaný signál je následně zesílen.
3. Anténa signál vyzáří do prostoru, kde je zachycen anténou přijímače.
4. Pásmovým filtrem je vybráno cílené přijímané pásmo.
5. Signál je demodulován pomocí demodulátoru, znovu zesílen a následně přechází na výstup, kde je možné jej dále zpracovat (např. pustit do sluchátek).

![Základní blokové schéma přenosu informací pomocí rádiových vln.](../../img/technologie_zaklady_vysilac_prijmac.svg)
*Základní blokové schéma přenosu informací pomocí rádiových vln.*

## Antény

Anténa slouží k přeměně elektrického signálu na rádiové vlny při vysílaní a ke zpětné přeměně rádiového signálu na elektrické proudy. Je tvořena jedním nebo více elektricky vodivými prvky propojenými s vysílačem či přijímačem. Díky odlišným tvarům a druhům antén lze dosáhnout odlišných charakteristik, nicméně cílem zůstává maximalizace zisku při zachování použitelných rozměrů.

### Parametry antén
- **Rozsah frekvencí** -- spektrum, ve kterém anténa funguje nejefektivněji. 
- **Zisk** -- udává, jak efektivně anténa vyzařuje energii v určitém směru.
- **Směrovost** -- způsob, jak anténa vyzařuje do prostoru. Typicky se rozlišují antény směrové, sektorové a všesměrové. U vysílačů ROB je žádoucí všesměrová anténa, která do všech úhlů vysílá ideálně stejně. Pro přijímače je naopak potřeba anténa směrová.
- **Polarizace** -- určuje rovinu, ve které kmitá vektor elektrické složky elektromagnetického vlnění. Aby byl přenos ideální, musí souhlasit polarizace vysílané a přijímané antény.
- **Impedance** -- komplexní složka odporu antény. Aby se výkon neodrážel, je potřeba mít impedanci antény shodnou s impedancí přívodního kabelu a vysílače/přijímače.

V ROB má volba vhodné antény zásadní vliv na směrovost přijímače (přesnost zaměřování) i na slyšitelnost a zaměřovatelnost vysílače. Základními typy používanými v ROB jsou následující:

### Dipól
Dipól je základní typ antény, tvořený dvěmi symetrickými rameny napájenými do centrálního bodu. Délka ramen je obvykle volena jako násobek vlnové délky, například λ/2 či λ/4. V praxi se delší dipóly než půlvlnné (délka ramene λ/4) příliš nepoužívají. Dipól může být modifikován či kombinován k vylepšení jeho vlastností -- například křížený či skládaný dipól. Křížené dipóly jsou obvykle používány pro vysílače v pásmu 144 MHz.

![Schématický diagram dipólové antény.](../../img/technologie_zaklady_dipol.svg)
*Schématický diagram dipólové antény.*

### HB9CV
Anténa HB9CV je směrová anténa s tvarem písmene H, má dva napájené prvky, jejich délka ovlivňuje vyzařovací diagram. I při menší velikosti může mít parametry srovnatelné s větší tříprvkovou Yagi anténou. HB9CV je používaná na většině domácích příjmačů ROB pro pásmo 144 MHz.

![Anténa HB9CV a příklad jejího vyzařovacího diagramu.](../../img/technologie_zaklady_hb9cv.png)
*Anténa HB9CV a příklad jejího vyzařovacího diagramu. [Zdroj](https://ok2ppk.cz/img/pg/rob3u.png)*

### Yagi
Yagi je směrová anténa sestávající z jednoho napájeného prvku (obvykle skládaný dipól), doplněných o několik pasivních prvků -- reflektoru a direktorů.Může mít lepší směrovost za cenu větší délky. Tyto antény jsou používáné zejména v zahraničních konstrukcích přijímačů pro pásmo 144 MHz.

![Schématický diagram Yagi antény.](../../img/technologie_zaklady_yagi_diagram.svg)
*Schématický diagram Yagi antény.*

![Příklad vyzařovacího diagramu Yagi antény.](../../img/technologie_zaklady_yagi_vyzarovani.svg)
*Příklad vyzařovacího diagramu Yagi antény. [Zdroj](https://www.electronics-notes.com/images/antenna-yagi-radiation-pattern-polar-diagram-02.svg)*