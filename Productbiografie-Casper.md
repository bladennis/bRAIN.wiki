# Week 1
In week 1 zijn we begonnen met het nieuwe project. We hebben als groepje voor de bRAIN opdracht gekozen en ik heb de taak voor de API op me genomen. In het projectomschrijving kwam namelijk naar voren dat we doormiddel van weerdata op te halen moeten aangeven wanneer gebruikers hun regenton vol zitten. Als voorbeeld hiervoor werd de KNMI API opgenoemd als potentie om toe te passen.

Gedurende deze week heb ik onderzoek naar de API gedaan en gekeken wat de mogelijkheden waren. Hieruit kwam naar voren dat de API nogal onduidelijk was in hoe het gebruikt zou moeten worden en dan op hun eigen website voorbeeld fetches niet werken. Ik ging zelf via een standaard JavaScript fetch kijken of ik enige data kon ophalen, maar kreeg helaas geen succes.

Omdat dit probleem ontstaan was ben ik gaan kijken naar een alternatieve API. Hier bij ben ik bij de Open Meteo API uitgekomen, een gratis API waarmee je allemaal weerdata kan ophalen die goed onderhouden werd. Na enige dingen uitproberen en testen kon ik dan ook concluderen dat we met deze API verder konden en hetzelfde resultaat kunnen boeken die anders met KNMI API gedaan moest worden.

Deze week hebben we ook een Weekly Nerd gehad over een persoon in het werkveld die ging vertellen hoe ze binnen het bedrijf te werk gaan met welke tools. Hierin kwam Svelte naar voren en dit leek me een mooie moment om toe te passen in ons project voor wat extra uitdaging. Ik gooide het idee in de groep en nadat iedereen ermee akkoord was heb ik de taak op me genomen om het op te gaan zetten. Toen ik dit gedaan had ben ik bezig geweest met basis routing van een aantal pagina's, het opzetten van static assets die we dan kunnen inladen en een eerste fetch waarvan de data ingeladen op pagina's werden.

![image](https://github.com/DennisHvA/bRAIN/assets/56598338/ceeb492c-b907-48c3-ad62-ffbe94adedc6)

Op vrijdag hadden we dan onze eerste gesprek met de opdrachtgevers. Het was een relaxte eerste ontmoeting en ze zijn erg geinteresseerd in wat we doen. Tijdens het gesprek hebben we onze eerste design's laten zien en het eerste klikbare prototype getoond op basis van de projectomschrijving. Ze waren al redelijk tevreden met wat we tot dusver hebben kunnen maken en hebben verder feedback gegeven aan ons. We konden verder met ons designs die we nu dan ook met code kunnen gaan uitwerken.

# Week 2
In de tweede week ben ik begonnen met de prototypes die we nu nog in vanilla HTML, CSS en JavaScript gemaakt hebben voor het eerste gesprek om te zetten in Svelte. Aangezien we allemaal nog totaal nieuw hierin zijn was het even ontdekken hoe het framework dit oppakt. Na enige gepuzzel waren we eruit gekomen en konden we alles er in gaan verwerken.

![image](https://github.com/DennisHvA/bRAIN/assets/56598338/1c1acca4-5447-4444-a764-7af08dbf4063)

Data tonen in Svelte werkt ook net even anders, dus ik ben bezig geweest met het inladen van de fetch data uit de Open Meteo API en hoe ik die wil tonen op de pagina. We hebben als design besloten om een soort week kalender te tonen op de home pagina waarin je kan zien wanneer het regent. Wanneer er regen valt laten we regendruppels zien en anders niet. Hier hebben we later nog getoond hoeveel mm er zou vallen.

Verder heb ik hier en daar wat tweaks gedaan in de code om het netter te maken en ben ik voornamelijk bezig geweest in het oefenen met Svelte en hebben we digitaal contact gehad met de opdrachtgever op vrijdag.

# Week 3
In het gesprek de vorige week hebben we te horen gekregen dat het liefst voor meerdere gebruikers gebruikt moet kunnen worden (indien dit ons lukt binnen de tijd) en om dit mogelijk te kunnen maken met we database opzetten en gaan kijken naar mogelijke manieren van authenticatie van verschillende gebruikers. Hiervoor kwam de methode van een magic link via email naar voren als idee. Verder hebben we besloten om ons te gaan verdiepen in Hygraph en GraphQL voor het opzetten van onze database.

Ik ben deze week dan ook druk bezig geweest in het aanmaken van zo'n databases, het leren van GraphQL en hoe we die doormiddel van de node module graphql-request kunnen communiceren tussen Svelte en Hygraph. Ook ben ik druk bezig geweest met permissies voor de endpoint en het uitvoeren van queries en mutations en hoe dat in z'n werking gaat.

Voorbeeld van een query om data op te halen:

![image](https://github.com/DennisHvA/bRAIN/assets/56598338/3cbb5802-09e5-4461-8397-471ca2d1e779)

En de data die ik er vervolgens uit krijg:

![image](https://github.com/DennisHvA/bRAIN/assets/56598338/64f37477-ba4a-45dd-8844-272f672fab1a)

# Week 4
Gedurende de vierde week ben ik begonnen met het toepassen van de database in de applicatie, ik ben bezig geweest met de onboarding pagina om de ingevulde data in de database gestopt te krijgen die vervolgens op de gegevens pagina weer getoond kunnen worden. Na een tijdje te hebben zitten proberen was dit me gelukt voor alle tekst inputs. Dit was nog niet gelukt voor de options omdat ik continu de waarde "on" kreeg. Om wel verder te kunnen met de prototype heb ik gekozen om voor nu de waarde van een plat dak standaard mee te sturen. Deze is ook het makkelijkst toe te passen in de berekening van hoeveel water we hebben opgevangen.

![image](https://github.com/DennisHvA/bRAIN/assets/56598338/1c080d48-79b4-4f14-8e74-681e1ca64946)

Ik heb alle data uit onze database verder als test allemaal een keer geloopt op de pagina om te zien hoe we dit samen met Svelte kunnen tonen, aangezien dat graphql standaard maar 10 resultaten liet zien was het nodig om een "last" argument mee te geven in de query, ter test hebben we nu maar 1000 neergezet omdat we weten dat we daar bij lange na niet terecht zullen komen. Dit zit nog niet in de onderstaande screenshot verwerkt.

![image](https://github.com/DennisHvA/bRAIN/assets/56598338/4bfa0862-9b46-4799-8013-6e825e65b730)

# Week 5
In de laatste week ben ik veel bezig geweest met het afronden van alles, zo ben ik bezig geweest met de onboarding zo maken dat je pas naar volgende stap kan als je de velden hebt ingevuld (anders word er aangegeven wat nog niet ingevuld is) en heb ik de laatste elementen op de home pagina dynamisch gemaakt en de animaties gekoppeld aan de juiste momenten zoals leeg maken van de ton.

Als eerst ben ik gaan kijken hoe ik per stap kan controleren of de inputs in alleen die niet ingevuld zijn. Dennis had hier al een hele stap ingemaakt aangezien hij ook de code voor de stappen had uitgeschreven. Ik heb na wat kleine tweaks de check kunnen toevoegen die ervoor zorgt dat je alleen verder gaat wanneer alles ingevuld is.

![image](https://github.com/DennisHvA/bRAIN/assets/56598338/3c72625a-1d05-40df-ace4-f7e321ffa6bd)

Vervolgens ben ik bezig geweest met het leeg maken van de ton zelf op de home pagina. Als eerst met het koppelen van de animatie zelf. Alle CSS voor de animatie was al in orde gemaakt en ik hoefde alleen de script die ervoor zorgt dat het getoond werd te maken. Dit doen we door 100% te delen door de maximale inhoud van de ton en dat te vermenigvuldigen met de huidige inhoud. Deze percentage geven we vervolgens als CSS variabelen mee aan de juist object in een SVG om de goeie grootte te krijgen.

![image](https://github.com/DennisHvA/bRAIN/assets/56598338/355ec73e-f0cb-476f-bc49-588e1ec26eb3)

Daarnaast ben ik met de leeg functionaliteit zelf bezig geweest en heb ik ervoor gezorgd dat de waardes naar 0 gaan wanneer dit uitgevoerd wordt. Daar is vervolgens de animatie aangekoppeld en heb ik de waardes boven de ton aangepast.

![image](https://github.com/DennisHvA/bRAIN/assets/56598338/6d2da1af-e072-4c08-b12b-f6725537da01)

Als allerlaatste heb ik een kleine opzet gemaakt van hoe het eruit zou zien als de ton vol zou zijn en welke notificatie dan getoond moet worden. Wederom was het design ervoor al uitgewerkt en was dit voornamelijk een dingetje in JavaScript waarbij een class werd toegevoegd wanneer die vol is.