# Labo 9 - reflecties

Naam: Chair Ahmed

## 1. Strepen

- De hoek van de tweede kolom op 45deg in plaats van 135deg: wat verandert er?

hoek 45deg in plaats van 135deg → de strepen lopen de andere kant op, het is een spiegelbeeld. De hoek is de richting van de gradient en de strepen staan er haaks op.

- `repeating-linear-gradient` vervangen door `linear-gradient` in de derde kolom: wat zie je, en waarom?

linear-gradient in plaats van repeating-linear-gradient → alleen bovenaan één zwart blok, de rest is wit. Een gewone gradient herhaalt niet en de laatste kleur blijft doorlopen.

## 2. Naar Camille Walala

- Hoeveel elementen staan er in de HTML voor de twaalf rode blokjes, en hoeveel voor de twaalf ruiten?

blokjes en ruiten → 1 element voor de twaalf rode blokjes en 1 element voor de twaalf ruiten, want de gradient herhaalt zichzelf en tekent het patroon in één vak.

- De volgorde omgekeerd bij één snipper (`rotate(15deg) translateY(-1rem)`): waar staat hij nu, en waarom?

rotate(15deg) translateY(-1rem) in plaats van translateY(-1rem) rotate(15deg) → het streepje staat ongeveer even hoog maar iets meer naar rechts, want na het draaien wijst "omhoog" scheef en translateY schuift dan langs die scheve richting (8.3).

## 3. Maaklab Linkeroever: inschrijven

- De query string na het verzenden (alles achter het vraagteken):

  naam=ahmed+chair&email=chair.ahmed.81%40gmail.com&telefoon=0478%2F06.48.83&postcode=9111&workshop=3d-printen&aantal=2&ervaring=beetje&opmerking=De+2+persoon+heeft+geen+ervaring&akkoord=ja

- Welke namen herken je erin?

  Naam, email, telefoon, postcode, workshop, aantal, ervaring, opmerking, akkoord → dat zijn de name-attributen die ik zelf in mijn HTML schreef. Het id zie je er niet in.

- Zonder `name` op één veld: wat ontbreekt er?

  Geen name → dat veld staat niet in de query string. Het wordt niet verstuurd, ook al heb ik er iets in getypt.

- Zonder `required` op Naam, met een leeg veld: wat doet de browser, en wat zegt dat over validatie in de browser?

  Geen required → de browser verstuurt het formulier gewoon met een leeg veld. Met required stopt de browser en zegt hij dat het veld ingevuld moet worden. De browser controleert dus zelf voor het verzenden, door de attributen in de HTML.

## 4. Filmhuis Dok: aanmelden

- `:invalid` in plaats van `:user-invalid`: wat zie je nog vóór je iets typte, en hoe heet dat?

  :invalid in plaats van :user-invalid → de velden en foutmeldingen zijn al rood en zichtbaar vóór ik iets typte, want een leeg verplicht veld is meteen ongeldig. Het formulier opent rood. :user-invalid wacht tot ik het veld heb ingevuld en verlaten (9.6).

- Een fout veld krijgt een kleur, een dikkere rand en een zin: waarom drie signalen?

  kleur + dikkere rand + zin → kleur alleen is niet genoeg, want kleurenblinde bezoekers zien rood niet goed. De dikkere rand en de zin zeggen het ook zonder kleur, en de zin legt uit wat er mis is. Kleur is nooit de enige drager van betekenis (7.8).

- `outline: none` op de velden: wat ben je kwijt als je door het formulier tabt?

  outline: none → ik zie niet meer waar ik ben als ik met Tab door het formulier ga, want er is geen ring meer. Wie met het toetsenbord werkt, weet dan niet welk veld actief is (9.7).

## 5. Dierenasiel Zonnehoek: vragen en menu

- Escape en een klik naast het menu sluiten het: wie doet dat, en waar staat die code?

  popover → de browser sluit het menu zelf bij Escape en bij een klik ernaast. De code staat in de HTML: het attribuut popover op de nav en popovertarget="menu" op de knop. Er is geen JavaScript en geen CSS voor nodig (8.8).

- Je opent een tweede vraag: wat gebeurt er met de eerste, en welk attribuut regelt dat?

  name="vragen" → de eerste vraag sluit vanzelf als ik een tweede open, want alle details-elementen hebben dezelfde name en dan mag er maar één open zijn. Dat attribuut staat in de HTML, op elke details.

- Met het toetsenbord: bereik je de knop, de links en de vragen, en wat doen Enter en de spatiebalk op een vraag?

  Tab → ik kom op de knop en op alle vragen. De links van het menu bereik ik pas als het menu open is. Enter en spatiebalk → klappen de vraag open of dicht, net als een klik (F8.9).

## Thuis: B8.1 (platform-element) en B9.1 (met AI of zonder AI)

Welke route koos je? Welk platform-element gebruikt je site? Wat gebeurt er nog niet met je formulier? Bij de AI-route: prompt en onbewerkte output staan in `site/review/`, en dit corrigeerde ik (met verwijzing naar de sectie of het foutnummer):

1. 
2. 
3. 
