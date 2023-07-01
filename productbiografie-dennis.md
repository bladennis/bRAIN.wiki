# Productbiografie

## Inhoudsopgave

* [Week 1](#week-1)
* [Week 2](#week-2)
* [Week 3](#week-3)
* [Week 4](#week-4)
* [Week 5](#week-5)

## Week 1

Deze ben ik van start gegaan met het project.

Dinsdag hadden we de kickoff op school over het programma van het project. We dachten de opdracht met zijn allen samen te doen, omdat bij andere cases dit ook het geval was. Helaas mocht dit niet dus hebben we de groep opgedeeld in 2 groepen van 3 personen. Dus nu maken we 2x hetzelfde product... 

In de middag zijn we naar het bedrijf gegaan voor de briefing. Dit ging goed en het was helder wat de opdracht was. We hebben ook meteen afspraken gemaakt over de volgende meetingen.

Omdat we een korte tijd hadden om iets te maken hadden we besloten om niet meteen volop te gaan coderen. We hebben besproken hoe de app er ongeveer uit zou moeten zien en een flow bedacht. Voor de opdracht is een api nodig om te erachter te komen hoeveel regen er gaat vallen. Hiervoor had het bedrijf de [KNMI API](https://developer.dataplatform.knmi.nl/apis) voorgesteld om te gaan gebruiken. Hier heb ik naar gekeken, maar ben ik niet uitgekomen. Het is niet duidelijk wat welke api, hoe hij werkt en wat je kan verwachten. Toen ik er niet uitkwam heeft een teamgenoot er naar gekeken maar hij kwam er ook niet uit. 

Ik heb de Github opgezet. Een begin aan de readme gemaakt, de debrief geschreven, een project bord opgezet, een wiki opgezet en alvast een deel van het prototype in code gezet. Ik ben bezig geweest met de onboarding om deze alvast neer te zetten met de juiste HTML elementen. 

Vrijdag hadden we een afspraak met het bedrijf over onze voortgang. Hieruit kwamen de volgende punten naar boven
* Liefst KNMI, een mail naar KNMI sturen als we er niet uitkomen hoe hij werkt
* Dakformaat waar de regenton aan verbonden zit
* Ziet er goed uit
* Alles zit erin
* Huisstijl van hun website gebruiken vond hij goed

[Een eerste opzet van de onboarding](https://github.com/DennisHvA/bRAIN/tree/html-flow)

<img width="842" alt="Scherm­afbeelding 2023-07-01 om 15 20 44" src="https://github.com/DennisHvA/bRAIN/assets/94405795/08074a61-4a9d-4bf6-b7db-b50bfe8d4bce">

## Week 2

Deze week ben ik bezig geweest met het design over te zetten naar code. 

Ik heb onderzoek gedaan naar hun huidige website en gekeken welke styling zij gebruiken. Ik heb verschillende elementen geïnspecteerd om te kijken wat hun gebruiken. Alle belangrijke styling heb ik met CSS variabelen aangemaakt. 

Dingen die ik heb aangemaakt zijn:
* Fonts
* Kleuren
* Schaduwen
* Buttons
* Links
* Inputs

Verder ben ik ook bezig geweest met de onboarding om the zetten in code. Afgelopen week had ik de stappen van de onboarding in aparte pagina's gezet, maar dit leek mij toch niet een goed idee. Als je alle stappen op 1 pagina hebt hoef je maar 1 keer een form te submitten. Ik ben bezig geweest met JavaScript om te zorgen dat steeds maar 1 stap te zien zou zijn en door de stappen met buttons. Ook ben ik bezig geweest met een soort progress bar die update aan de hand van de stap. Zo kan de gebruiker goed zien waar hij is. 

Ook heb ik met mijn groepje besloten om dit project met Svelte te gaan maken. Door het meest recente hoorcollege en docenten die vertelde dat dit een fijne framework was en een betere React was werden wij geïnspireerd. Wij hebben allemaal nog geen ervaring met een framework, dus leek dit voor ons interessant om te leren. Ook hoorde we dat de instapsdrempel vergeleken met React veel simpeler was, docenten er verstand van hebben en door de skills die we tijdens de minor hebben geleerd dit voor ons een haalbaar doel zou moeten zijn. 

Nu we nog niet heel veel code hadden leek het ons een goed idee om meteen met Svelte te gaan beginnen. Zo kunnen we vanaf 0 leren en hoeven we niet op het laatst alles om te zetten zonder te weten hoe het werkt. 

Aan het einde van de week had ik de onboarding met werkende JavaScript in Svelte gemaakt en gestyled met alle variabelen. Tijdens het voortgangsgesprek met het bedrijf kwam het volgende eruit. 
* Een soort statistieken pagina
* Een voorbeeld geven hoeveel water je hebt gespaard. bvb hoeveel voetbalvelden
* Het moet groen en bewust zijn
* Design maken voor de homepagina/ regenton
* Animaties zouden leuk zijn

```css
{
    --hue-color: 190;

    --color-blue-dark: #384b61;
    --color-blue-light: #7faec5;
    --color-white: white;
    --color-grey: #fafafa;
    --color-green: #4ecd5d;

    --color-title-dark: var(--color-blue-dark);
    --color-title-light: var(--color-blue-light);
    --color-body: hsl(var(--hue-color), 24%, 35%);

    --color-hover: hsl(var(--hue-color), 64%, 15%);

    --color-background: white;

    --font-title: 'Raleway', sans-serif;
    --font-body: 'Open Sans', sans-serif;

    --font-size-1: 2.5rem;
    --font-size-2: 1.5rem;
    --font-size-body: 1rem;

    --font-weight-medium: 500;
    --font-weight-semi-bold: 600;

    --shadow: 0 4px 6px rgba(174, 190, 205, .3);
}
```

<img width="457" alt="Scherm­afbeelding 2023-07-01 om 15 28 15" src="https://github.com/DennisHvA/bRAIN/assets/94405795/f21d1b9b-9aed-4505-a260-cc7859874f65">

## Week 3

Deze week heb ik het design verbeterd en Svelte beter gaan leren

Ik ben bezig geweest om visuals te maken voor de app. We hadden nog geen regenton gemaakt het home scherm, dus dit was de eerste prioriteit. Ik heb op hun website gekeken naar hun visuals en die gekopieerd naar illustrator. Hetzelfde heb ik gedaan voor een aantal afbeeldingen van regentonnen en die heb ik in feiten om mijn "artbaord" heen gezet. Zo krijg je een soort moodboard effect. Door dit te doen kan ik snel zien of wat ik maak goed bij de stijl past. Ik heb de regenton zo gemaakt dat ik hem makkelijk zou kunnen animeren. Het idee is dat de hoeveelheid water in de regenton klopt met de visual. Ook heb ik andere visuals gemaakt voor de onboarding, het menu en de tijdlijn op het homescherm. 

Ik samen met mijn team bezig geweest met de flow van de applicatie. Vorige week hadden we de basis, maar nu zijn we gaan brainstormen om dit verder uit te breiden. We hebben nagedacht welke pagina's we allemaal nodig zouden moeten hebben naast de homepagina, hoe we statistieken willen laten zien en hoe we omgaan met de meldingen die moeten worden verstuurd. 

Deze week hebben we extra contact gehad met de opdrachtgever. Ze hadden ons nog extra input gegeven, omdat we afgelopen vrijdag tot de conclusie kwamen dat wij hier nog behoefte naar hadden. Toen we de input kregen hebben we als team hierover gesproken en heb ik dit teruggekoppeld naar het bedrijf. We hebben aangegeven hoe wij dit zagen, de stand van zaken laten weten en hebben de visuals laten zien.  Hier hebben we ook weer reactie op gehad en toen zijn we weer verder gegaan.

Ook ben ik verder gegaan met de onboarding. Afgelopen week had ik een werkende onboarding, maak hij klopte niet helemaal volgens de standaarden. Het submitten van de form ging niet helemaal goed omdat de stappen niet op een semantische manier in de code stonden. Ik heb alle stappen een fieldset gegeven en alleen bij de laatste stap de button een submit functie gegeven. Zo heb ik een hele nette form die ik later meteen kan gebruiken voor de database. Hieraan heb ik ook local storage toegevoegd om de data op te slaan en te laten zien. Ook klopte de styling nog niet helemaal. Ik heb alle visuals in de onboarding verwerkt en wat styling toegepast. Ook heb ik de radio buttons veranderd. Ik koppel radio buttons aan een volgend label. Waardoor als ik op een label klik, hij de radio button selecteert. Ik heb de radio buttons verstopt, waardoor je alleen de labels ziet met visuals. Als je een label(input) selecteert veranderd de achtergrond. Dit allemaal met alleen CSS. 

Deze week ben ik een stuk wijzer geworden met Svelte. Ik heb geleerd hoe de structuur een beetje in elkaar zit en ik ben zelf al componenten gaan bouwen. Zoals voor de header, de navigatie en sectie waar de data worden laten zien. Zoals ik verteld heb, was ik bezig met localstorage. Alleen kwam ik erachter dat de code die ik geschreven had niet werkte in Svelte. Ik ben op onderzoek gegaan hoe ik dit moest doen, en ik heb voor elkaar gekregen hoe ik mijn code moest omzetten.

```html
<input type="radio" name="daktype" id="plat" checked />
<label for="plat">
   <img src="/images/plat.png" alt="">
</label>
<input type="radio" name="daktype" id="schuin"/>
<label for="schuin">
   <img src="/images/schuin.png" alt="">
</label>
   <input type="radio" name="daktype" id="punt"/>
<label for="punt">
   <img src="/images/punt.png" alt="">
</label>
```

```css
input[type=radio]:checked + label {
  background-color: var(--color-blue-light);
  transition: .5s;
}
```

<img width="435" alt="Scherm­afbeelding 2023-07-01 om 15 35 11" src="https://github.com/DennisHvA/bRAIN/assets/94405795/2db5631c-34c8-48d5-a79e-7195c4e9b048">

## Week 4

Deze week ben ik een stuk technischer bezig geweest. 

Afgelopen week was ik onder andere bezig met de onboarding. Ik heb ook verteld dat ik deze zo opgezet dat ik deze had klaar staan om te gebruiken met een database. Vorige week werkte hij met localstorage, en deze week zijn we bezig geweest om de data in de database te zetten. Mijn teamgenoot heeft hier al meer ervaring mee dus heb ik hier meegekeken om te testen hoe dit werkt. We gebruiken Hygraph en ik heb hier toegang voor. Ik heb misschien niet veel code hierover geschreven maar ik heb wel veel meegekeken en geprobeerd dit begrijpen. Zoals waardes in de database aanpassen lukt allemaal goed. 

Ook ben ik bezig geweest om van het prototype een PWA te maken. Het prototype moet voor mobiel werken, en het liefst ook een app zijn dus leek ons dit wel een must dat hij installable is. Omdat we in Svelte werken gaat dit natuurlijk anders, dus heb ik veel gezocht en de docs gebruikt om erachter te komen hoe dit precies moet. Ik heb een service worker toegevoegd die tot nu toe nog niets doet, een manifest en nog wat andere kleine dingen zodat hij installable was. 

Ik heb de onboarding nog aangepast. Uit de design review bleek dat het allemaal nog niet duidelijk was. Vooral waarom er bepaalde gegevens ingevuld moeten worden en of de gebruiker weet wat de data is. Ik heb dit dus iets andere neergezet en de styling nog iets aangepast. 

Ook heb ik de onboarding die ik vanilla JavaScript had gemaakt werkend gemaakt met Svelte. Dus kostte erg veel tijd omdat dit best lastig vond om te begrijpen. Ik heb veel de docs en ook chatgpt gebruikt. Ik begrijp het nu nog steeds niet precies, en ik zou het ook niet zo uit mijn hoofd kunnen schijven.

```svelte
<script>
import { onMount } from 'svelte';

let currentStep = 1;
let circles;
let steps;

onMount(() => {
   circles = document.getElementsByClassName('circle');
   steps = document.getElementsByClassName('step');
   updateProgressIndicator();
 });

function updateProgressIndicator() {
   for (let i = 0; i < circles.length; i++) {
      if (i === currentStep - 1) {
        circles[i].style.backgroundColor = 'var(--color-green)';
      } else {
        circles[i].style.backgroundColor = 'transparent';
      }
    }
 }

 function nextStep() {
    if (currentStep < steps.length && document.getElementById(`step-${currentStep}`).checkValidity()) {
      steps[currentStep - 1].classList.remove('active');
      currentStep++;
      steps[currentStep - 1].classList.add('active');
      updateProgressIndicator();
    }
 }

 function previousStep() {
    if (currentStep > 1) {
      steps[currentStep - 1].classList.remove('active');
      currentStep--;
      steps[currentStep - 1].classList.add('active');
      updateProgressIndicator();
    }
 }
</script>
```

<img width="413" alt="Scherm­afbeelding 2023-07-01 om 15 36 57" src="https://github.com/DennisHvA/bRAIN/assets/94405795/02be8cdc-14f4-488d-bff2-b50736615c74">

## Week 5

Deze week gingen de puntjes op de i

Om de onboarding helemaal af te maken heb ik nog extra illustraties gemaakt. Eerst hadden we dat je moest invullen wat het dakoppervlak was, maar uit feedback kwam dat gebruikers dit vaak niet weten. En al helemaal niet als het een schuin of een puntdak is. Dus heb ik versimpeld door oppervlakte van je huis in te vullen. Het idee is dat we hier dan een factor/percentage op zetten voor een punt of schuin dak. Ook heb ik dat als je in het begin bijvoorbeeld een punt dak kiest, dat je dan bij de oppervlakte van je dat ook een puntdak te zien krijgt. Dit heb ik met CSS gedaan met de :has selector :)

Ik heb aardig wat code gerefactord. Ik vind van mijzelf dat ik al snel de juiste html elementen gebruik, maar mijn teamgenoten wat minder. Dus ik heb deze week best vaak wat code omgezet. Zoals divs weggehaald en images uit p tags gehaald :o . Ook heb ik aardig wat oude code weggehaald, comments en andere dingen. 

Afgelopen week moesten we het design van de homepagina omgooien omdat hij niet praktisch was. Hierdoor was het design een stuk minder mooi geworden en moest dit echt veranderen. De weersverwachting en de omgeving van de ton waren de grootste pijnpunten. Hier ben ik mee bezig geweest om allereerst een design en icoontjes te maken. Daarna heb ik een nieuwe homepagina opgezet. Ik heb het design erin gezet en alle Svelte componenten aan toegevoegd. 

Verder heb gekeken naar responsiveness van voornamelijk de onboarding en de weersvoorspelling. De buttons van de onboarding gingen op gekke plekken staan bij een smal scherm. Bij de weervoorspelling lukte het mijn team al een hele tijd niet om dit goed te krijgen. De blokjes een vaste waarde geven werkte niet dus heb ik hier naar gekeken. Ik kwam op calc en dit heb ik voor het eerst gebruikt. Heel handig en dit ga ik zeker vaker gebruiken. 

Ook was ik deze week vrij proactief bezig. Ik heb best veel gestuurd en ook veel in het project board gedaan. In het begin van de week ben ik zelf door de app gegaan en gekeken wat er ontbrak en dit als taken toegevoegd. We hebben hier naar gekeken en aangevuld waar nodig. Ik heb veel taken verdeeld en echt de controle genomen zodat we langzamer hand alle taken hadden gedaan die nodig waren voor de core functionaliteit.

Wil je weten waar we zijn geëindigd? Bekijk het [https://b-rain.vercel.app/](prototype) of de [design rationale](https://github.com/DennisHvA/bRAIN/blob/main/DesignRationale.pdf) :)