# Přijímače pro ROB
Přijímače pro ROB jsou z hlediska požadovaných funkcí velmi jednoduché -- musí umožňovat ladění frekvence, kontrolu hlasitosti a co největší směrovost pro kvalitní zaměřování. Praktická vnitřní konstrukce je však výrazně složitější a většina závodníků si dnes své příjímače sama nestaví.

Moderní přijímače většinou kromě analogových obvodů zpracovávají signál i digitálně. To umožňuje použít další funkce, jako je přesnější dolaďování, uložení frekvencí do paměti či automatické upozornění na konec relace. Někteří výrobci začali experimentovat s zapojením displejů a automatických atenuátorů do konstrukce přijímačů, což výrazně mění samotné zaměřování. V ČR se však stále běhá hlavně na manuální ovládání a proto tyto funkce nebudou dále rozebírány.

## Přijímače pro pásmo 3,5 MHz
V pásmu 3,5 MHz se vlna díky své relativně velké délce (cca 85,66 m -- odtud název osmdesátka) šíří napřímo, bez odrazů od terénních překážek. Díky tomu roste hlasitost při příjmání signálu exponenciálně s přibližováním k vysílači.

![Šíření signálu v pásmu 3,5 MHz.](../../img/technologie_prijimace_sireni_80m.jpg)
*Šíření signálu v pásmu 3,5 MHz. [Zdroj](https://ardf.cz/images_obsah/1225903406-trenink-mladeze.pdf)*

Přijímač jako takový obsahuje dvě antény -- dle použité konstrukce se jedná o feritovou / kruhovou / rámovou anténu, doplněnou o anténu prutovou. Při samotném zaměřování je použitá feritová anténa, která má velmi ostré minimum. Díky tomu je možné určit osu směru vysílače. Následně je pomocí spínače připojena k feritové anténě i anténa prutová, čímž dojde ke změně vyzařovacího diagramu do tvaru kardiody (odtud název "srdíčko") a je tak možné zvolit správný směr ze dvou minim.

![Zaměřování pomocí feritové antény.](../../img/technologie_prijimace_ferit.png)

![Určení směru pomocí kombinace antén.](../../img/technologie_prijimace_prut.png)
*Určení směru vysílače pomocí kombinace feritové a prutové antény. Fialové šipky značí změřené směry vysílače. [Zdroj](https://openardf.org/ardf-open-equipment-project/r3500d-80m-ardf-receiver/)*

Poměrně pěkně je vysvětlen princip funkce přijímače ve videu [zde](https://youtu.be/zTDFhWWPZ4Q?t=917), ačkoliv se nejedná přímo o video pro ROB a je použitý zahraniční typ přijímače.

## Přijímače pro pásmo 144 MHz
Přijímače pro pásmo 144 MHz obvykle používají pouze jednu anténu v závislosti na konstrukci -- typicky Yagi či HB9CV. Princip je jednoduchý -- při správném natočení antény ve směru vysílače má anténa maximální zisk a tím pádem je i přijímaný signál nejsilnější. Kvůli zadním lalokům antény signál nezmizí ani při otočení přijímače do opačného směru.

![Zaměřování vysílače na dvoumetru.](../../img/technologie_prijimace_zamerovani_2m.jpg)
*Zaměřování vysílače na dvoumetru pomocí směrové antény. [Zdroj](https://ardf.cz/images_obsah/1225903406-trenink-mladeze.pdf)*