## 1. Wat is de core functionaliteit?
De core functionaliteit van de scroller is om door een lijst van items te kunnen scrollen zodat je deze kan bekijken.

## 2. Schets interactie

Schets: 
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/08b6cc96-e476-4e74-92a2-947eed88a4ec)

## 3. HTML componenten / breakdown schets
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/106d2ff3-b574-4ed7-ad7b-6575bc8af5db)

Dit is uiteindelijk de html die ik heb gebruikt:
```html

<body>
<div class="container">
    <ul id="cards">
        <li class="card" id="card1">
            <img src="assets/img/boek1.jpeg" class="card-body" alt="lord of the rings the two towers" width="500" height="800">
        </li>
        <li class="card" id="card2">
            <img src="assets/img/boek2.jpeg" class="card-body" alt="lord of the rings the fellowship of the ring" width="500" height="800">
        </li>
        <li class="card" id="card3">
            <img src="assets/img/rich-dad-poor-dad.jpg" class="card-body" alt="rich dad poor dad" width="500" height="800">
        </li>
        <li class="card" id="card4">
            <img src="assets/img/het-leven-van-een-loser.jpg" class="card-body" alt="het leven van een loser" width="500" height="800">
        </li>
    </ul>
</div>
</body>

```

## HTML Test
De html werkt goed op zowel firefox arc en chrome de core functionaliteit scrollen door de lijst  is nog steeds goed te gebruiken!
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/3ea112f7-fa81-4753-9512-796e586dd76c)

## 5. Voeg CSS toe
Ik heb met css gezorgd dat het alles netjes onder elkaar staat en er leuk uit ziet 

```css
 /* Stijlen voor de body */
        body {
            background-color: #2E3537;
        }

        /* CSS-variabelen definiëren */
        :root {
            --cards: 4;
            --cardHeight: 60vh;
            --cardTopPadding: 2em;
            --cardMargin: 4vw;
        }

        /* Stijlen voor de container */
        .container {
            display: flex;
            justify-content: center;
            width: 50%;
            margin: 0 auto;
        }

        /* Stijlen voor de kaartenlijst */
        #cards {
            list-style: none; /
            padding-left: 0;
            display: grid;
            grid-template-columns: 1fr; /* Eén kolom */
            grid-template-rows: repeat(var(--cards)), var(--cardHeight); /* Herhaal de rijen */
            gap: var(--cardMargin);
            padding-bottom: calc(var(--cards) * var(--cardTopPadding));
            margin-bottom: var(--cardMargin);
        }

        /* Index variabelen voor de kaarten */
        #card1 { --index: 1; }
        #card2 { --index: 2; }
        #card3 { --index: 3; }
        #card4 { --index: 4; }

        /* Stijlen voor individuele kaarten */
        .card {
            position: sticky;
            top: 0;
            padding-top: calc(var(--index) * var(--cardTopPadding)); /*vermenigvuldigd de padding van de top met het index cijfer van de kaart zodat deze op volgorde liggen*/
        }

        /* Stijlen voor de inhoud van de kaarten */
        .card-body {
            box-sizing: border-box;
            border-radius: 50px;
            box-shadow: 0 0 30px 0 rgba(0, 0, 0, 1);
            height: var(--cardHeight);
            display: flex;
        }

        /* Hover-effect voor de kaarten */
        .card:hover {
            scale: 1.15;
            rotate: 10deg;
            transition: 0.1s ease-out;
        }
```

## 6. test de css
Op arc chrome en firefox werkt mijn css precies hetzelfde!
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/67efacc9-fb1b-4d7d-9bfa-ea7ab65585c0)

## 7. enhance
Ik heb in mijn css gelijk de enhance stap gezet ik wou namelijk proberen dit zonder javascript mogelijk te maken zodat het zo toegankelijk mogelijk is!

## Pleasurable
Om deze website pleasurable te maken heb ik ervoor gezorgd dat het net lijkt of je door een stabel kaarten/ boeken aan het bladeren bent. Dit geeft een leuk effect en een leuke feeling aan de website. Ik heb dit component voor OBA ontworpen omdat het goed past bij ouderwets tussen boeken zoeken / bladeren.


