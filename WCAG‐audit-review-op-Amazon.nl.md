# Amazon
[Amazon](https://www.amazon.nl/) is een commercieel internationaal bedrijf waar goederen op worden verkocht overal op de wereld.

## 1 De Lighthouse test
Bij deze test kijk ik hoe toegankelijk de website is. 

![image](https://github.com/user-attachments/assets/4cdcb6a9-cc4b-40d9-bc13-310f29cb7f10)

Uit deze test blijkt dat de performance van de website erg goed is, 98. Alleen is de Accessibility lager, z'n 89. 
Dit blijkt uit de volgende onderdelen

### contrast
Links zijn afhankelijk van kleur om onderscheidbaar te zijn.
Dit word niet terug gevonden in de navigationbar.

![image](https://github.com/user-attachments/assets/2446dda9-7ab9-4ff7-85d5-6e0a737c48f5)

Dit zou simpel kunnen worden opgelost door een kleur toe te voegen die zwaar in contrast is met de andere kleur, waardoor bij het klikken of hoveren je duidelijk ziet dat je gebruik maakt van een link of knop.

### Navigation
Sommige elementen hebben een [tabindex]-waarde groter dan 0.
Hierdoor creëert het een onverwachte tabvolgorde, waardoor de pagina minder handig wordt en de indruk kan wekken dat bepaalde elementen worden overgeslagen.

![image](https://github.com/user-attachments/assets/a3502da8-cf35-4bc6-86c0-689554476c9e)

Dit kan je oplossen door de tabindex op 0 te zetten of de tabindex volledig weg te laten.

***

Sommige headers staan ​​niet in aflopende volgorde,
Goed geordende kopjes die geen niveaus overslaan geven de semantische structuur van de pagina weer waardoor het gemakkelijker wordt om te navigeren en te begrijpen bij mensen met een handicap

![image](https://github.com/user-attachments/assets/b1494c5e-ba6a-4933-b067-84c0298f76eb)

Dit kan worden opgelost door de juiste headers te gebruiken op volgorde van H1-H6, zonder een niveau over te slaan. Hierdoor word het logisch.

### Best practices
linkjes / Touch targets hebben niet voldoende grootte en afstand. Hierdoor is het moeilijk te activeren via je controls. Dit hebben bijvoorbeeld ouderen veel.

![image](https://github.com/user-attachments/assets/32721750-acf5-449a-bbfb-cf4a3603925a)

Dit kan simpel worden opgelost door de elementen groter te maken, zodat ook ouderen makkelijker gebruik kunnen maken van de site.

### Names and labels 
Afbeeldingen hebben elementen met [alt]-attributen die overbodige tekst hebben. Informatieve elementen moeten gericht zijn op korte, beschrijvende alternatieve tekst. Alternatieve tekst die exact hetzelfde is als de tekst naast de link of afbeelding is mogelijk verwarrend voor screen reader users, omdat de tekst dan twee keer wordt gelezen.

![image](https://github.com/user-attachments/assets/bc6ea1ad-371b-48ca-949c-1637dc51bf0e)

De alt weg te laten of aan te passen lost dit probleem op, en zorg ervoor dat er geen verwarring ontstaat.

## 2 De Handmatige tests
Lighthouse is een geautomatiserde test, die veel voorkomende toegankelijkheidsproblemen kan testen. Echter, een geautomatiseerde test is nooit voldoende om een website goed op toegankelijkheid te testen. Hiervoor moet ik nog een aantal handmatige tests uitvoeren en beoordelen.

* Er is geen skiplink, een link die links boven komt zodat je gelijk naar de belangrijkste inhoud van de pagina gaat.

* tab indicator werkt goed van links naar rechts van boven naar onder, en zijn er weinig met een tabindex van -1.

* screenreader niet uitgestest, wel gelezen dat dit mogelijk is op amazon, klik [hier](https://www.amazon.nl/-/en/gp/help/customer/display.html?nodeId=GUUVBZ8WGVFP8R8X&ref_=nav_foot_accessibility).

* Via de aXe extension gecheckt op laag contrast. 
![image](https://github.com/user-attachments/assets/4a65e607-d7e4-4f2d-aa22-b393da1b0fdc)

Zoals je ziet is er maar 1 probleem, namelijk de link, dit zagen we ook al in De Lighthouse test.