## 1. Beschrijving
**Beschrijf in eigen woorden wat dit component is, en wat de core functionaliteit is.**

De core functionaliteit van deze functie is het bekijken van content doormiddel van scrollen, door een rij van blockquotes. Als enhancements heb je bijvoorbeeld scrollsnap de buttons maar ook de mooie opmaak ervan.

## Ontwerpen
Mijn schets van de carousel functie.

![WhatsApp Image 2024-03-28 at 14 04 42](https://github.com/Daan645/progressive-enhancement/assets/54812898/7c356275-617e-46ce-824a-a0ba20cd821b)

## HTML
Voor de html wil ik article, section, blockquote, en buttons gebruiken. Deze elementen zijn ook goed betrouwbaar omdat deze een hoge score hebben op can i use, en op het moment dat deze niet worden ondersteund rendert html de content alsnog!

**Section**
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/685538a1-5872-4660-bd3b-ee8c9aafc827)

**Article**
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/0e6b1589-eee4-4a26-bc85-24cc53f8eb55)

**Blockquote**
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/68ba477e-57e8-499c-95a0-039105812016)

**Button**
![image](https://github.com/Daan645/progressive-enhancement/assets/54812898/08f64edf-b25a-4652-8889-48bf821534da)


## 3. HTML
Laag 1:
Voor laag 1 de html heb ik besloten article, section, blockquote, en buttons te gebruiken deze elementen scoren hoog op can i use en zijn semantisch. 

```html
<section>
    <article>
        “Websites leren bouwen, én praktijkervaring opdoen?”
    </article>

    <article>
        <blockquote>
            “FDND is de enige HBO-opleiding voor Frontend Development in Nederland, in twee jaar stomen wij jou klaar
            voor het werkveld”
        </blockquote>
    </article>

    <article>
        <blockquote>
            “Je werkt bij ons aan échte projecten voor échte opdrachtgevers”
        </blockquote>
    </article>

    <article>
        <blockquote>
            “In het studiomodel werken studenten onder begeleiding van coaches en experts uit het vakgebied aan
            praktijkgerichte opdrachten”
        </blockquote>
    </article>

    <article>
        <blockquote>
            “Bij FDND leer je websites bouwen en andere belangrijke skills die jij in de praktijk toe kan passen”
        </blockquote>
    </article>

    <article>
        <blockquote>
            “Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5”
        </blockquote>
    </article>
</section>
    <button id="previousButton">
        Vorige
    </button>

    <button id="nextButton">
        Volgende
    </button>
```

## 4. HTML test
Ik heb de html getest op arc, chrome en firefox. Deze zag er overal goed uit!

## 5. CSS



