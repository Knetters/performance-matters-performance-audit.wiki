# Performance Audit voor mediamarkt.nl

PageSpeed Insights resultaat: https://developers.google.com/speed/pagespeed/insights/?url=https%3A%2F%2Fwww.mediamarkt.nl%2Fnl%2F&tab=desktop

## Largest Contentful Paint (LCP) 1,5s
Wat meet het: de laadtijd van het grootste element op het scherm, zoals een afbeelding of video.
Hoe te verbeteren: optimaliseer afbeeldingen en video's voor webformaat en gebruik lazy loading om te voorkomen dat grote elementen de paginasnelheid beïnvloeden.

## Cumulative Layout Shift (CLS) 0,05
Wat meet het: de stabiliteit van de lay-out tijdens het laden van de pagina.
Hoe te verbeteren: geef afbeeldingen en video's vaste afmetingen en zorg voor een gereserveerde ruimte om lay-outverschuivingen te voorkomen.

## First Contentful Paint (FCP) 1,1s
Wat meet het: de tijd vanaf het laden van de pagina tot het verschijnen van het eerste zichtbare element op het scherm.
Hoe te verbeteren: minimaliseer het aantal onnodige verzoeken en scripts die de laadsnelheid vertragen. Je kan door midden van `<script src="demo_defer.js" defer></script>` scripts aan het begin van de pagina zodat dat niet achteraf moet gebeuren.

## Speed Index (SI) 2,0s
Wat meet het: de algehele snelheid van het laden van de pagina.
Hoe te verbeteren: optimaliseer de grootte van afbeeldingen, combineer en comprimeer bestanden en scripts om de paginalaadtijd te verminderen.

## Total Blocking Time (TBT) 0,3s
Wat meet het: de tijd die een pagina blokkeert door hoofdthreadactiviteiten uit te voeren.
Hoe te verbeteren: minimaliseer het aantal en de grootte van scripts en resources die de hoofdthread van de browser blokkeren.

## Opportunities
Verminder het aantal HTTP-verzoeken door bronnen samen te voegen.
Maak gebruik van browser caching om herhaalde verzoeken te verminderen.
Minimaliseer CSS en JavaScript om de paginasnelheid te verbeteren.

## Diagnostics
Gebruik efficiëntere afbeeldingsindelingen om de paginagrootte te verminderen.
Verminder de grootte van de JS- en CSS-bronnen om de paginasnelheid te verbeteren.

## Conclusie
Over het algemeen presteert de website van Mediamarkt redelijk goed, maar er zijn nog verbeterpunten om de laadtijd te optimaliseren en de paginasnelheid te verbeteren. Er zijn kansen om het aantal verzoeken te verminderen, bronnen samen te voegen en efficiëntere indelingen voor afbeeldingen te gebruiken. Het minimaliseren van CSS en JavaScript-bestanden kan ook helpen om de paginasnelheid te verbeteren.