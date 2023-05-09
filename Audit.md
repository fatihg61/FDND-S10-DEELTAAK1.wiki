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

