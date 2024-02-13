# Analysefase profile card - serverside
> 10-02-2024 onderzocht en gedocumenteerd

_Elke frontender bij FDND stelt zichzelf binnen de tribe voor door middel van een visitekaartje. De data voor het visitekaartje staat in een database die te bereiken is via de API op [whois.fdnd.nl](https://whois.fdnd.nl/). Met deze data ga ik mijn visitekaartje redesignen._

In semester 1 hebben we ons voornamelijk gefocust op de statische inhoud. In het statische web waren webpagina’s vast en veranderden niet zonder handmatige updates. Met het gebruik van JavaScript aan de client side werd het web vervolgens dynamisch. Hier lag de focus op interactive elementen.

Dit semester, aan de serverside, draait de aandacht om dynamische gegevensverwerking en beveiliging. Dynamische inhoud verwijst naar webpagina elementen die tijdens het gebruik kunnen veranderen, bvb in reactie op interacties van de gebruiker of wijzigingen in de database. Dynamische inhoud kan zich dus aanpassen en bijwerken zonder dat de hele pagina opnieuw wordt geladen. Hier gaan wij ons deze semester meer in verdiepen en op focussen.

***

## Client side
<details><summary> Uitleg</summary>
### Wat is het?
- De client side verwijst naar de kant van een webapplicatie die op de computer of het apparaat van de gebruiker draait.
- Dit omvat dus de webbrowser van de gebruiker, waarin HTML, CSS en JavaScript worden uitgevoerd.

### Wat gebeurt er daar?
- HTML definieert de structuur van de webpagina
- CSS geeft de pagina stijl en lay out
- JavaScript zorgt voor interactie en dynamiek

### Doel:
- Weergeven en tonen van inhoud aan de gebruiker
- Verzorgen van gebruiksinteracties
- Beheer van gebruikservaring
</details>


## Server side
<details><summary>Uitleg</summary>

### Wat is het?
- De server side verwijst naar de kant van een webapplicatie die op de server draait.
- Dit omvat dus de serversoftware die wordt gebruikt om verzoeken van de client te verwerken.

### Wat gebeurt er daar?
- Verwrking van aanvragen en het leveren van dynamische inhoud aan de client
- Communicatie met databases

### Doel:
- databasebeheer en toegang
- Verwerking van gegevens
- Server beveiliging en configuratie
</details>

### samenwerking
In principe werken de client en serverside samen in een webapplicatie. De client side zorgt dus voor de gebruikersinterface en ervaring, terwijl de serverside zorgt voor de verwerking van gegevens. De client side is dus wat de gebruiker ziet en interactie mee heeft, terwijl de serverside de achterliggende kracht is die verantwoordelijk is voor het verwerken van gegevens en het leveren van informatie aan de client.

### communicatie
De client en server communiceren via HTTP protocollen. De client stuurt verzoeken naar de server ( bvb een GET verzoek om info op te halen), en de server reageert met de gevraagde gegevens.

> Kortom; De client is het deel van de applicatie waarmee de gebruiker rechtstreeks communiceert, terwijl de server het deel is dat de bedrijfslogica en gegevensverwerking afhandelt. De communicatie tussen de client en de server vindt plaats via de HTTP verzoeken en antwoorden, vaak in de vorm van JSON gegevens.

***

## Het doel van het werken op de server inplaats van de browser

**Gegevensverwerking:** 
- De server is verantwoordelijk voor het verwerken van bedrijfslogica en het beheren van gegevens. Dit omvat het uitvoeren van berekeningen, het valideren van gegevens, het communiceren van databases etc. Dit is belangrijk voor de veiligheid van gegevens.
**Beveiliging:** 
- Veel gevoelige bewerkingen, zoals het bijwerken van gebruikersgegevens of het verwerken van betalingen, moeten op de server worden uitgevoerd om de veiligheid te waarborgen. Als deze bewerkingen direct in de browser worden uitgevoerd, zou dit de beveiliging van de applicatie in gevaar brengen.

### Hoe wordt backend toegepast in tegenstelling tot frontend?
**Admin (backend/server)**: 
- Een server, die vaak wordt beheerd door een backend developer of beheerder, is verantwoordelijk voor het beheren van bedrijfslogica, het verwerken van gegevens en het aanbieden van API routes. Deze server kan ook communiceren met een database om gegevens op te slaan, op te halen, bij te werken en te verwijderen.


***
> 11-02-2024
# Het gebruiken van Node.js om mijn profile card te rebuilden

## Wat is Node.js?

Node.js is een JavaScript runtime omgeving die wordt gebruikt om Javaccript code buiten een webbrowser uit te voeren. Het stelt dus developers in staat om serverside scripts uit te voeren, waardoor ze dynamische webpagina’s kunnen maken. Hiermee kan ik gegevens ophalen uit de database voor een interactievere gebruikerservaring. Node.js wordt vaak gebruikt voor serverside rendering. Hiermee wordt bedoelt dat de server de HTML  files genereert en naar de browser stuurt.

> lees meer over hoe ik Node.js toepas tijdens dit project in de bouwfase





