## 🛫 Take-Off

Ik heb meerdere keren door de bouwfase doorlopen, omdat ik meerdere ontwerpen wilde uitwerken. 
Na de sprint review heb ik namelijk geprobeerd de ontvangen feedback zo goed mogelijk te verwerken.
En door verschillende websites te laten zien aan de opdrachtgevers krijg ik een breder beeld van hun wensen.
Het begon met een enkele pagina, waarin ik een grid vulde met WCAG principes of toepasselijke afbeeldingen.
De volgende dag had ik meteen een ander ontwerp, dat veel duidelijk was. Dit heb ik uitgewerkt en getoond aan de opdrachtgevers tijdens sprint review 1.
Na de ontvangen feedback heb ik deze twee laten samensmelten. Hieronder behandel ik mijn laatst uitgewerkte ontwerp.

## 🛬 Landingpage

Om de welkom sectie van de landing page te maken heb ik `display: grid;` gebruikt. En door middel van `grid-template-columns: repeat(3, 1fr);` en `grid-template-rows: repeat(2, 1fr);` op de container en bijvoorbeeld `grid-column: 1 / 3;` met `grid-row: 1 / 2;` op de tekst en svg, kan ik licht overlappende elementen maken. Hierdoor vind ik de layout wat speelser en moderner tonen.
Net onder het introductie blokje wilde ik knoppen plaatsen. Deze knoppen zijn eigenlijk een `<a>`-element en moeten de gebruiker een beetje sturen. Ik heb er twee naast elkaar gezet met de linker (begin hier) `href="/html/toolboard.html"` brengt de gebruiker naar een andere pagina. Daarentegen brengt de rechter (lees meer) de gebruiker een andere sectie op dezelfde pagina door een landmark aan te roepen `href="#uitleg"`.
Deze `<section id="uitleg">` toont wat belangrijke informatie over de website, toegankelijkheid en de urgentie om nu toegankelijker te worden.
Dit heb ik nu mogelijk gemaakt met een grid. Voor op desktop versie geef ik de blokken een `aspect-ratio: 1/1;` mee, zodat het perfecte vierkanten worden.

## ⚙️ Toolboard

Het Toolboard is nog in de maak, maar de componenten heb ik wel. De WCAG-principes toon ik via een `<details>` element waarin ik een `<summary>` meegeef, als kopje. De summary heeft ook een `<input type="checkbox">`, waarmee de gebruiker z'n progressie kan bijhouden. Deze progressie is terug te zien in de #side-nav. Ik ga de progressie in een oplopende balk tonen met daarnaast in cijfers, aangezien niet ieder principe hetzelfde aantal richtlijnen omvat. Deze progressie statussen ga ik door middel van JavaScript laten luisteren naar de checkboxen.

## 📏 Responsive

Ik heb zowel een desktop versie als een mobile versie gemaakt. Dit heb ik gedaan door gebruik te maken van twee media queries. 
De eerste heeft een breakpoint op `1650px` en verandert de kolommen van de `#uitleg` `<section>` naar `grid-template-columns: repeat(2, 1fr);`. Dit zorgt ervoor dat de kolommen zo veel mogelijk ruimte binnen deze sectie innemen, zodat de content zolang mogelijk leesbaar blijft en de scherm breedte niet wordt overschreden. Ook past deze breakpoint de letter groottes aan naar `font-size: var(--medium-size);`. Vervolgens komt de twee breakpoint op `max-width: 1120px`, wat ik eigenlijk nog een beetje te vroeg vind. Deze media query brengt een hoop aanpassingen aan, zoals `vw`, `grid-template-columns`, `#welkom` `<section>` en het laatste grid item `#toolgankelijk`. Die laatste was namelijk eerst twee columns breed, terwijl dat nu niet meer zou passen. Dit heb ik opgelost door de `grid-column` te overschrijven met `grid-column: span 1;` en `rid-row: span 2;`, zodat er meer ruimte onderaan beschikbaar is.