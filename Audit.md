## Audit page

## Gekozen website: facebook.com

![image](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/c3e4c38c-8452-468f-b8e4-5161e0186c1e)

## Largest Contentful Paint (LCP)

### Uitleg

De LCP is een methode die gebruik maakt van de render time van het grootste gevonden image of text element. De genomen tijd wordt gemeten vanaf het begin van het laden van de pagina. Er zijn maar een paar elementen die meegenomen worden voor deze methode, namelijk de volgende:

* <img> elementen
* <image> elementen in een element
* <video> elementen met een [poster foto](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video#attributes) (de poster foto laadtijd wordt gebruikt)
* Een element met een background image dat wordt geladen als een [url()](https://developer.mozilla.org/docs/Web/CSS/url()) functie (in plaats van [CSS gradient](https://developer.mozilla.org/docs/Web/CSS/CSS_Images/Using_CSS_gradients))
* [Block-level](https://developer.mozilla.org/docs/Web/HTML/Block-level_elements) elementen met text nodes of andere inline-level text elementen children.

De grootte van het gekozen element wordt pver het algemeen gemeten gebaseerd op de grootte van het element in de viewport. Als de grootte van het element is veranderd van zijn meegegeven waarde, dan wordt de kleinste waarde genomen als meting.

## Resultaten

### Baseline

![232455010-299c1126-37d0-4e39-948d-3142129e72bc](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/e5630f1f-e847-4f87-b028-1554e7cedf57)

### User experience (Last 28 days)

![image](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/eb6a4792-f6f0-4ff7-9d61-a07a24099fcc)

### Meting (Mobile)

![image](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/254df544-0316-4a41-b2ca-b1454f44e416)

## Verbetering

### Verwijder bronnen die weergave blokkeren.

Bronnen blokkeren de eerste weergave (FP) voor je pagina. Overweeg kritieke JS/css inline te leveren en alle niet-kritieke JS/stijlen uit te stellen.

### Beperk niet-gebruikt JavaScript

Beperk niet-gebruikt JavaScript en stel het laden van scripts uit totdat ze nodig zijn zodat er minder bytes worden verbruikt door netwerkactiviteit.

### Beperk niet-gebruikte css

Beperk niet-gebruikte regels uit stylesheets en stel css uit die niet wordt gebruikt voor content boven de vouw zodat er minder bytes worden verbruikt door netwerkactiviteit.

## Cumulative Layout Shift (CLS)

## Uitleg

CLS is een meting van de grootste collectie aan layout shift scores die gegenereerd worden door onverwachte layout shifts. Een layout shift is het evenement dat plaatsneemt op het moment dat een element van positie veranderd tussen frames, oftewel beweegt. Een verzameling van deze layout shifts in een korte tijd wordt een session window genoemd en de session window met de hoogste layout shift score wordt gebruikt als CLS meting. De layout shift score wordt toegewezen gebaseerd op de hoeveelheid beweging.

## Resultaten

![233022175-a9a24115-9e90-4698-8734-8a118e1bfcba](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/f76205d6-c584-463f-85cc-c5f5ca70eb3a)

### User experience (last 28 days)

![image](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/09ea8aa6-68b5-4017-8d77-2091a613e216)

### Meting (Mobile)

![image](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/a267610a-4a97-4500-a045-e63e5e110768)

## Verbeteringen

### Afbeeldingselementen hebben geen expliciete width en height

Stel een expliciete breedte en hoogte in voor afbeeldingselementen om opmaakverschuivingen te verminderen en CLS te verbeteren.

## First Contentful Paint (FCP)

## Uitleg

FCP is een meting van de genomen tijd tussen het starten van de pagina en het inladen van het eerste deel van de site. Het kan elk deel van de site zijn maar de meting neemt alleen de volgende elementen mee:

* text
* images (including background images)
* <svg> elements
* non-white <canvas> elements

## Resultaten

## Baseline

![233025180-7baf291d-ef8e-4ae9-9b8d-5465e5fa4bc5](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/49db2b12-2f8e-4e14-9537-a40f9aa252fd)

### User experience (last 28 days)

![image](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/c744de0b-a681-420f-881b-d0027fc98c36)

### Meting (Mobile)

![image](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/f941544f-8c49-456b-bd01-74701cde1f65)

## Verbeteringen

### Verwijder bronnen die de weergave blokkeren

Bronnen blokkeren de eerste weergave (FP) voor je pagina. Overweeg kritieke JS/css inline te leveren en alle niet-kritieke JS/stijlen uit te stellen

### Beperk niet-gebruikte css

Beperk niet-gebruikte regels uit stylesheets en stel css uit die niet wordt gebruikt voor content boven de vouw zodat er minder bytes worden verbruikt door netwerkactiviteit.

## Speed Index (SI)

## Uitleg

SI is een meting van de genomen tijd tussen het starten van de pagina en het eerste visueel waarneembaar element. Deze score wordt gemeten door een video te nemen van de pagina tijdens het laden en de frames te tellen tussen de start en het eerste visuele element. Er wordt dan gebruik gemaakt van de [Speedline Node.JS module](https://github.com/paulirish/speedline) om een Speed Index te genereren.

## Resultaten

![233025180-7baf291d-ef8e-4ae9-9b8d-5465e5fa4bc5](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/49db2b12-2f8e-4e14-9537-a40f9aa252fd)

### Baseline

![233027570-6eb6f29b-9dca-48ba-afbc-9ba61adce6d8](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/c13dd1f5-b4dc-42e3-8aea-68d922e69b42)

### Meting (Mobile)

![image](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/9a6bedda-2f3c-4742-a927-c8f3742787a8)

## Total Blocking Time (TBT)

### Uitleg

TBT is een meting van de totale tijd waarin de gebruiker van een website geblokkeerd wordt van interactie. Dit wordt gemeten door de blocking gedeeltes van alle long tasks te meten en deze op te tellen. Een long task is een taak of evenement die meer dan 50ms duurt. Het blocking gedeelte hiervan is alle genomen tijd na de 50ms. Als een taak bijvoorbeeld 70ms nodig heeft om uit te voeren, dan is het blocking gedeelte dus 20ms.

## Resultaten

### Baseline

![233030912-5a31f7d0-f276-4035-94af-972ffa6e4842](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/83089d98-87f1-49e1-8651-af322ac8e5e4)

### Meting (Mobile)

![image](https://github.com/fatihg61/performance-matters-performance-audit/assets/112856020/b92d2ee2-9447-40dd-8ba5-1ea57929611f)

## Verbetering

### Voorkomen dat verouderde JavaScript wordt geleverd aan moderne browsers

Met polyfills en transformaties kunnen verouderde browsers nieuwe JavaScript-functies gebruiken. Voor moderne browsers is dit meestal niet nodig. Volg voor je gebundelde JavaScript een implementatiestrategie voor moderne scripts op basis van module/nomodule-detectie. Dan beperk je namelijk de hoeveelheid code die naar moderne browsers wordt gestuurd, terwijl oudere browsers ondersteund blijven.

### Primaire threadbewerkingen minimaliseren 

Overweeg de tijd te verminderen die aan het parseren, compileren en uitvoeren van JS wordt besteed. Het leveren van kleinere JS-payloads kan hierbij helpen
