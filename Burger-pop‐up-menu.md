## 1. Wat is de core functionaliteit van de functie
De core functionaliteit is dat mensen het menu kunnen bekijken. uiteindelijk wil ik dat deze inklapbaar is zodat dit ruimte bespaart.

## 2. Schets
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/c702d9f8-e793-4103-85e6-8617daf1aa2e)

## 3. Hmtl en breakdown schets
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/e22c7b66-755f-4a9f-87cf-f9d21157d02b)

Mijn html laag bestaat uit een input zodat ik alle componenten kan activeren zonder js. Mijn menu bestaat uit een nav, ul met li:
```html

<header>
    <input type="checkbox" id="menu-toggle" class="hidden-checkbox">
    <label for="menu-toggle" class="hamburger-menu" aria-label="menu knop">
        <span></span>
        <span></span>
        <span></span>
    </label>
    <nav class="menu" id="menu">
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
</header>

```

## 4. Test de HTML
De HTML ziet er hetzelfde uit op arc firefox en chrome

![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/410fe8c4-6d31-4989-a64b-f48200e8c884)

## 5. Voeg css toe
Ik heb doormiddel van de input kunnen zorgen dat alles zonder javascript werkt. Het menu en de spans veranderen door de :active van de input te gebruiken en deze dan samen te voegen met de bijpassende classes door de `+` te gebruiken.

```css

 .hidden-checkbox {
            display: none;
        }

        /*hamburger menu knop styling*/
        .hamburger-menu {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background-color: white;
            border: none;
            width: 5em;
            height: 5em;
            border-radius: 20%;
            cursor: pointer;

            box-shadow: 3px 6px 10px dimgray;
        }

        .hamburger-menu span {
            background-color: black;
            width: 2.5em;
            height: 5px;
            margin: 0.3em;
            transition: all 0.3s ease;

        }

        .hidden-checkbox:checked + .hamburger-menu {
            border-bottom-right-radius: 0;
            border-bottom-left-radius: 0;
        }

        /*Wanneer hidden checkbox checked is pakt hij het eerst volgende element aangrenzend en selecteerd daarvan het eerste element met het type span*/
        .hidden-checkbox:checked + .hamburger-menu span:nth-of-type(1) {
            transform: translateY(0.9em) rotate(-45deg);
            width: 3em;
        }

        .hidden-checkbox:checked + .hamburger-menu span:nth-of-type(2) {
            background-color: transparent;
            width: 5px;
        }

        .hidden-checkbox:checked + .hamburger-menu span:nth-of-type(3) {
            transform: translateY(-0.9em) rotate(45deg);
            width: 3em;
        }


        /*menu styling*/

        .menu {
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background-color: white;
            margin: 0;
            width: 5em;
            border: none;
            border-bottom-left-radius: 10%;
            border-bottom-right-radius: 10%;
            box-shadow: 3px 6px 10px dimgray;
        }

        ul {
            list-style: none;

            padding: 0;

        }

        li {
            margin: 0;
        }

        a {
            text-decoration: none;
            color: black;
            font-weight: bold;
            margin-top: 0.5em;
        }


        /*Wanneer hidden checkbox checked is pakt hij het eerst volgende element aangrenzend en gaat vervolgens door naar het tweede element die aan die class grenst*/
        .hidden-checkbox:checked + .hamburger-menu + .menu {
            display: flex;
        }

```

## 6. test de enhanced versie
De enhanced versie werkt op arc firefox en chrome hetzelfde!

![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/d6c69dc4-c902-4681-a151-45cfca754c7a)

## Pleasurable
Ik heb de site pleasurable gemaakt door de hamburger te laten veranderen in een kruisje in een overgang, dit geeft een leuk effect. Ook heb ik het menu dat uitklapt zo gemaakt dat het precies in de knop valt alsof het een geheel is.




