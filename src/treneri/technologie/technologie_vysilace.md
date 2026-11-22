# Vysílače pro ROB

Komplexnost dnešních vysílačů z hlediska konstrukce by opět vystačila na několik specializovaných kapitol, ne-li knih. V tomto případě je tak popsáno jen naprosto nutné minimum. Tato kapitola je vztažena na vysílače značky OK2BWN od Jiřího Marečka, které jsou v ROB nejrozšířenější. Vysílače od verze Trainer umožňují vysílání v obou pásmech ROB pouze v závislosti na použité anténě -- vysílač pak automaticky vysílá ve správném pásmu.

![Vysílač CONTEST.](../../img/technologie_vysilace_contest.jpg)
*Vysílač CONTEST od firmy OK2BWN.*

## Fungování vysílače v pásmu 3,5 MHz
Při vysílání v pásmu 3,5 MHz vysílač pouze klíčuje, tj. přerušuje vysílání nosné vlny a tímto způsobem vytváří znaky Morseovy abecedy. Jako anténa zde slouží osmimetrový vertikálně umístěný zářič (zkrácený dipól) s zemním systémem v podobě stejně dlouhé protiváhy. Dají se také použít tři protiváhy umístěné s úhlem 120° mezi sebou.

Aby vysílače byly schopny vysílat maximálním výkonem, je potřeba, aby impedance antény byla přizpůsobena impedanci vysílače. V radiotechnice je obvykle volena nominální hodnota impedance 50 Ohmů.

Na impedanci antény má vliv kromě použitého materiálu i vlastní instalace díky parazitním reaktancím a kapacitancím. Je tak nutné po zapnutí doladit impedanci pomocí přizpůsobovacího obvodu uvnitř vysílače. U starších modelů se ladění provádí manuálně pomocí otáčení příslušného ladícího prvku, novější vysílače se dolaďují automaticky za použití servomotoru v první relaci vysílání. Z toho důvodu je nutné zapnout vysílač až po finální instalaci antény. 

## Fungování vysílače v pásmu 144 MHz
Vysílače v pásmu 144 MHz používají pro své fungování amplitudovou modulaci A2A, tj. se v rytmu telegrafních značek klíčuje nosná vlna.

Jako anténa se používají různé typy dipólů s horizontální polarizací, umístěné obvykle cca 2-3 metry nad zemí. Pro maximální efektivitu vysílání je důležité umístit anténu vodorovně, tj. bez doteků okolních větví atd. Antény a jejich konektory jsou přizpůsobené na požadovanou impedanci od výrobce a dolaďování tak není potřeba. 