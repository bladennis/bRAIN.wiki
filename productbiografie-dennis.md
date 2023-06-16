# Week 1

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

# Week 2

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

# Week 3

Deze week heb ik het design verbeterd en Svelte beter gaan leren

Ik ben bezig geweest om visuals te maken voor de app. We hadden nog geen regenton gemaakt het home scherm, dus dit was de eerste prioriteit. Ik heb op hun website gekeken naar hun visuals en die gekopieerd naar illustrator. Hetzelfde heb ik gedaan voor een aantal afbeeldingen van regentonnen en die heb ik in feiten om mijn "artbaord" heen gezet. Zo krijg je een soort moodboard effect. Door dit te doen kan ik snel zien of wat ik maak goed bij de stijl past. Ik heb de regenton zo gemaakt dat ik hem makkelijk zou kunnen animeren. Het idee is dat de hoeveelheid water in de regenton klopt met de visual. Ook heb ik andere visuals gemaakt voor de onboarding, het menu en de tijdlijn op het homescherm. 

Ik samen met mijn team bezig geweest met de flow van de applicatie. Vorige week hadden we de basis, maar nu zijn we gaan brainstormen om dit verder uit te breiden. We hebben nagedacht welke pagina's we allemaal nodig zouden moeten hebben naast de homepagina, hoe we statistieken willen laten zien en hoe we omgaan met de meldingen die moeten worden verstuurd. 

Deze week hebben we extra contact gehad met de opdrachtgever. Ze hadden ons nog extra input gegeven, omdat we afgelopen vrijdag tot de conclusie kwamen dat wij hier nog behoefte naar hadden. Toen we de input kregen hebben we als team hierover gesproken en heb ik dit teruggekoppeld naar het bedrijf. We hebben aangegeven hoe wij dit zagen, de stand van zaken laten weten en hebben de visuals laten zien.  Hier hebben we ook weer reactie op gehad en toen zijn we weer verder gegaan.

Ook ben ik verder gegaan met de onboarding. Afgelopen week had ik een werkende onboarding, maak hij klopte niet helemaal volgens de standaarden. Het submitten van de form ging niet helemaal goed omdat de stappen niet op een semantische manier in de code stonden. Ik heb alle stappen een fieldset gegeven en alleen bij de laatste stap de button een submit functie gegeven. Zo heb ik een hele nette form die ik later meteen kan gebruiken voor de database. Hieraan heb ik ook local storage toegevoegd om de data op te slaan en te laten zien. Ook klopte de styling nog niet helemaal. Ik heb alle visuals in de onboarding verwerkt en wat styling toegepast. Ook heb ik de radio buttons veranderd. Ik koppel radio buttons aan een volgend label. Waardoor als ik op een label klik, hij de radio button selecteert. Ik heb de radio buttons verstopt, waardoor je alleen de labels ziet met visuals. Als je een label(input) selecteert veranderd de achtergrond. Dit allemaal met alleen CSS. 

Deze week ben ik een stuk wijzer geworden met Svelte. Ik heb geleerd hoe de structuur een beetje in elkaar zit en ik ben zelf al componenten gaan bouwen. Zoals voor de header, de navigatie en sectie waar de data worden laten zien. Zoals ik verteld heb, was ik bezig met localstorage. Alleen kwam ik erachter dat de code die ik geschreven had niet werkte in Svelte. Ik ben op onderzoek gegaan hoe ik dit moest doen, en ik heb voor elkaar gekregen hoe ik mijn code moest omzetten.

Dinsdag 