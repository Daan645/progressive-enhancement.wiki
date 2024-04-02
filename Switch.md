## 1. Beshcrijving
**Beschrijf in eigen woorden wat dit component is, en wat de core functionaliteit is.**
De core functionaliteit van deze functie is een input button naar geselecteerd of ongeselecteerd kunnen zetten.

## Ontwerpen
Mijn breakdownschets van de switch.
![WhatsApp Image 2024-04-01 at 17 34 42](https://github.com/Daan645/progressive-enhancement/assets/54812898/22f54820-a45c-4058-b77f-8a7871a19d4c)
Ik wil doormiddel van een input type checkbox de switch gaan maken. Ik kan deze namelijk koppelen aan een label en die dan een achtergrond geven en het bolletje met before.

## HTML

Voor de html wil ik label en input type checkbox gebruiken deze elementen kan ik aan elkaar koppelen op die manier de styling van een switch knop geven.

**Label**
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/3fed2904-396a-430e-a06d-ee530416652d)

**Input type= checkbox**
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/78647618-3729-4349-afed-8a8fbcc6d59e)


**De html code**
```html
<div class="container">
    <input type="checkbox" id="check">
    <label for="check" class="button" tabindex="0"></label>
</div>
```

## 4. Html test
Ik heb de html getest op arc, chrome en firefox. Deze zag er overal goed uit!

## 5. CSS
Ik heb de label gebruikt als de achtergrond van de switch, en een :before gebruikt om zo het bolletje te maken. Ook heb ik de checkbox gekoppeld aan de label zodat deze ook aan of uit kan. Vervolgens heb ik het label en de input checkbox op display none gezet.

```css

        /*container die alle content bij elkaar houdt*/
        .container {
            width: 100%;
            height: 100vh;
            background-color: white;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /*achtergrond voor checkbox*/
        .button {
            background-color: gray;
            width: 200px;
            height: 100px;
            border-radius: 200px;
            cursor: pointer;
            position: relative;
            /*maakt transitie van de button smooth*/
            transition: 0.2s ease-in-out;
        }

        input:focus-visible + .button {
            outline: 3px #050542;
            outline-offset: 5px;
        }

        /*ronde knop*/
        .button::before {
            /*zorgt ervoor dat de ronde knop boven de achtergrond zweeft*/
            position: absolute;
            display: flex;
            justify-content: center; /* Horizontale centrering */
            align-items: center; /* Verticale centrering */
            content: '';
            font-weight: bold;
            font-size: 2em;
            background-color: white;
            width: 90px;
            height: 90px;
            border-radius: 200px;
            margin: 5px;
            /*maakt de transition smooth wanneer deze checked is*/
            transition: 0.2s ease-in-out;
        }

        /*wanneer input checked is veranderd button ook*/
        input:checked + .button {
            /*background veranderd wanneer input checked is*/
            background-color: #66E5BF;

        }

        /*wanneer input checked is veranderd before ook*/
        input:checked + .button:before {
            /*	de before van de button verschuift op de x as*/
            transform: translateX(100px);
            content: 'aan';
        }

        input {
            /*verbergt de input knop*/
            visibility: hidden;
        }
```

## 6. CSS Testen
De css werkt goed op chrome, firefox en arc. De switch hoort zoals toebehoren!

## 7 Extra css
Ik heb een transition toegevoegd aan het aan en uit effect zodat dit smooth verloopt!

```css
 transition: 0.2s ease-in-out;
```


## 8. Enhanced testen

Ook de enhanced css werkte goed op chrome, arc en firefox de transitie zag er soepel uit!


