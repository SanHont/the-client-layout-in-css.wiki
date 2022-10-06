## Analyseren
We hebben de opdracht gekregen om Grid te leren voor layouts + de 9 basic layouts te maken in html. Voordat ik ben begonnen met de opdracht heb ik eerst deze guide voor Grid bestudeerd: [Complete guide to grid](https://css-tricks.com/snippets/css/complete-guide-grid/), nadat ik klaar was met bestuderen ben ik begonnen met onwerpen in de ontwerpfase.

De 9 layouts worden op de volgende manieren opgelost:

1. 2 columns en 3 rows
2. 1 columns en 4 rows
3. 2 columns en 3 rows
4. 2 columns en 2 rows
5. 2 columns en 3 rows
6. 3 columns en 2 rows
7. 2 columns en 3 rows
8. 3 columns en 2 rows
9. 2 columns en 3 rows

Tot slot ben ik begonnen bij basic layout 1 om een makkelijke start te hebben. Ik heb de repository van [the-client-layout-in-css](https://github.com/fdnd-task/the-client-layout-in-css) geforked en heb alle stappen van de development lifecycle doornomen.

## Ontwerpen
In de ontwerpfase heb ik 9 schetsen gemaakt van de 9 basic layout opdrachten die wij hebben gekregen, en 9 van de advanced layout. Deze schetsen kon ik goed gebruiken om makkelijk te zien hoeveel columns en rows ik nodig had om de juiste layout te maken. 
<br>Hier onder de 9 basic layout schetsen en 9 advanced layout schetsen:

<img src="https://user-images.githubusercontent.com/112860052/194051429-32dd851c-94c4-4de9-92c8-b8bf30718e4a.png" width="25%">
<img src="https://user-images.githubusercontent.com/112860052/194051444-d2343463-7887-453a-84bb-936547941198.png" width="25%">
<img src="https://user-images.githubusercontent.com/112860052/194059625-1a538ce7-95ba-43ed-807a-c91613fd4a1f.png" width="25%">

## Bouwen
Ik heb gebruikt gemaakt van grid met de volgende CSS properties:

* Met `grid-template-areas` zijn alle elementen binnen het grid gedefinieerd
* Met `grid-template-area` zijn de html document elementen op het grid toegepast
* Met `grid-template-columns` zijn de waardes van de kolommen aangepast (hoogte)
* Met `grid-template-rows` zijn de waardes van de rows aangepast (breedte)

_Hieronder een voorbeeld van basic layout 1:_

```css
    body {
      margin: 0 auto;
      max-width: 20em;
      gap: 5px;
      display: grid;
      grid-template-columns: 1fr 2.5fr;
      grid-template-rows: 1fr 5fr 0.7fr;
      grid-template-areas:
        'header header'
        'nav main'
        'footer footer';
    }
      }
```
_De namen van de html documenten op het grid zijn in deze opdracht niet veranderd en is overal hetzelfde_
```css
header{
  grid-area: header;
}

nav{
  grid-area: nav;
}

main{
  grid-area: main;
}

footer{
  grid-area: footer;
}
```

## Integreren
Als eerste heb ik een commit en push gedaan naar Github zodat ik mijn updates binnen het project altijd online terug kan vinden, dit is gedaan voor elke lay-out. Ik heb de eerste 9 basic lay-outs met `grid-template-area` gemaakt. Bij de eerste layout was het nog even kijken hoe het precies werkte maar daarna gingen alle basic layouts eigenlijk wel heel makkelijk. De advanced lay-outs vind ik wel lastig en zijn niet allemaal gelukt nog. Ik ben bij advanced layout 4 gekomen. 

Linkje naar mijn lay-outs:
<br>[lay-outs](https://sanhont.github.io/the-client-layout-in-css/src/)

## Testen
Voor de testfase heb ik de repository geopend via de directe link en heb een check gedaan of alles werkt (het werkt!). Verder heb ik vergeleken met andere mensen uit mijn squad of we een beetje het zelfde hebben. Toen kwam ik er achter dat we op verschillende manieren het zelfde hebben kunnen maken. Bijvoorbeeld door meer of minder rows/columns te gebruiken.