## 1. Beschrijving
De core functionaliteit is het tonen van informatie bij de bijpassende vraag. Dit kan verbeterd worden door het uit te laten klappen.

## 2. Ontwerpen
![WhatsApp Image 2024-03-29 at 18 24 52](https://github.com/Daan645/progressive-enhancement/assets/54812898/08f8b650-0543-46c6-84c9-57cb093b7b3f)
Ik wil door middel van het details element de p kunnen laten uitklappen en de style in deze state veranderen.


## 3. HTML
Ik wil de detail en de summary gebruiken voor deze interactie, omdat ik zo gebruik kan maken van de open state waardoor ik geen js nodig heb, op deze manier is de site toegankelijker.

**Details:**
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/22da9ef2-7cdd-4b99-a30a-aa77a91eaabb)
De details wordt door 97% ondersteund. Je ziet dat deze vooral op oudere versies niet bruikbaar zijn.

**Summary:**
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/78e95670-093a-4f08-be9e-9e44beb94b9b)
Bij summary is het ook hetzelfde geval, vooral bij de outdated versies van browsers wordt deze niet ondersteund.

Dit is hoe ik de detail en summary heb toegepast in de html.
```html
<details>
    <summary>
        Wat is frontend development?
    </summary>
    <p>
        Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij
        ons, je hebt dus geen voorkennis nodig
    </p>
</details>

<details>
    <summary>
        Moet ik al kunnen coderen?
    </summary>
    <p>
        Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, we kunnen je alles leren! Als je
        wel al voorkennis hebt, is dat alleen maar goed, dan kunnen we je helpen je skills te verbeteren en te verdiepen
        in de stof.
    </p>
</details>

<details>
    <summary>
        Wat is een Associate Degree?
    </summary>
    <p>
        Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5. Een Ad slaat een brug tussen het
        mbo-4 (niveau 4) en een hbo-bachelor (niveau 6). Met een Associate degree kies je voor een praktijkgerichte
        hbo-opleiding; je wordt opgeleid voor een beroep dat aansluit bij de praktijk. In dit geval word je opgeleid tot
        ‘frontend designer/developer' of kortweg ‘frontender’. Frontenders ontwerpen en maken interactieve,
        toegankelijke toepassingen voor het web. Frontenders werken binnen het gebied van software development,
        interactieontwerp en digitaal visueel ontwerp.
        Na afronding van deze tweejarige hbo-opleiding, krijg je een wettelijk erkend hbo-diploma met de graad Associate
        degree. Met dit Ad-diploma kun je direct aan de slag in het werkveld of doorstromen naar de bacheloropleiding
        Communication and Multimedia Design (CMD).
    </p>
</details>
```

## 4. HTML Test 
Ik heb de html getest in arc, firefox en chrome. De html ziet eruit zoals het hoort!

## 5. CSS
Ik heb basis css toegevoegd om een background color en de tekststijl aan te passen met de margins en borders.

## 6. CSS Test
De CSS werkt zoals het hoort op arc, firefox en chrome!

## 7. Extra CSS 
Ik heb de list style veranderd en deze een transform gegeven zodat deze weer veranderd in een kruisje.

Dit is het eindresultaat van mijn css:

```css
details {
            font-weight: bold;
        }

        summary, p {
            padding: 1em 1em 1em 3em;
        }

        details > summary {
            border: #050542 2px solid;
            width: 17em;
            margin: 1em 1em 0 1em;
            border-radius: 10px;
            cursor: pointer;
            position: relative; /* Nodig om pseudo-elementen te positioneren */
            list-style-type: none;
        }

        details > summary::before {
            content: '+';
            font-size: 2em;
            position: absolute;
            left: 0.5em;
            bottom: 0.1em;
            transition: transform 0.3s ease;
        }

        details[open] > summary::before {
            transform: rotate(45deg); /* Roteer het symbool wanneer de details worden geopend */

        }

        details > p {
            margin: 0 0 0 1em;
            width: 40em;
            background-color: #66E5BF;
            border-radius: 0 10px 10px 10px;
        }

        details[open] > summary{
            background-color: #66E5BF;
            border-radius: 10px 10px 0 0;
            border: none;

        }

        details[open]:first-of-type p,
        details[open]:first-of-type summary {
            background: #A675F5;
        }

        details[open]:nth-of-type(2) p,
        details[open]:nth-of-type(2) summary {
            background: #66E5BF;
        }

        details[open]:nth-of-type(3) p,
        details[open]:nth-of-type(3) summary {
            background: #FFFC86;
        }
```

## 8. Test met enhanced aanpassingen
Alles werkt zoals toebehoren!



