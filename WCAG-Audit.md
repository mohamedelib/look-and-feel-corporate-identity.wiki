Homepagina
Doel van deze pagina

De homepagina introduceert het Overlegplatform Associate Degrees. De bezoeker moet snel begrijpen waar het platform voor staat en meteen door kunnen klikken naar de belangrijkste onderdelen.

Relevante WCAG-principes:

* Waarneembaar: Informatie moet duidelijk zichtbaar zijn en afbeeldingen moeten begrijpelijk zijn met alt-teksten.

* Bedienbaar: Navigatie en knoppen moeten met het toetsenbord bereikbaar zijn.

* Begrijpelijk: Teksten moeten helder en gestructureerd zijn.

* De code moet werken met hulpmiddelen zoals screenreaders.

Focus van de beoordeling op deze pagina:

* Contrast tussen tekst en achtergrond

* Navigatie via toetsenbord

* Alternatieve tekst bij afbeeldingen

* Duidelijke linkteksten en consistente structuur

Bevindingen
1. Kleurcontrast

De pagina gebruikt donkere groentinten met witte tekst en zwarte tekst met een witte achtergrond. Deze combinatie haalt in de meeste gevallen de aanbevolen ratio van minimaal 4.5:1 voor gewone tekst.
<img width="478" height="646" alt="image" src="https://github.com/user-attachments/assets/3a27cad8-42f7-4763-ac4e-62fec089d910" />
<img width="477" height="652" alt="image" src="https://github.com/user-attachments/assets/b8109823-be88-4666-8e37-f185c7d97e30" />


2. Toetsenbordnavigatie

De tabvolgorde is logisch. De header, links en knoppen zijn standaard HTML-elementen en daardoor goed te bedienen met alleen het toetsenbord.

Hieronder focus states op header `<a href>`:
<img width="283" height="103" alt="image" src="https://github.com/user-attachments/assets/abde9542-3772-4a6d-bc55-c304b50da977" />
<img width="92" height="49" alt="image" src="https://github.com/user-attachments/assets/6febf8ee-82d6-4053-97b6-e0d53994e180" />


3. Alternatieve tekst voor afbeeldingen

De belangrijkste afbeeldingen op de homepagina hebben betekenisvolle beschrijvingen. Voorbeeld:

<img src="./fotos/hoofdfoto.png" alt="Gebouw van de deelnemende hogeschool">


Dit sluit aan bij WCAG 1.1.1: gebruikers die geen beeld kunnen zien begrijpen de inhoud alsnog.

4. Duidelijke buttons en links

“Lees meer” is te vaag.
WCAG wil dat een link duidelijk maakt waar je naartoe gaat.

Betere variant:

<a href="ad-dag.html">Lees meer over de Landelijke Ad-dag</a>

📘 WCAG-Wiki — Over ons
Doel van deze pagina

Hier laat het platform zien wie erbij betrokken zijn en hoe de organisatie eruitziet. 

Relevante WCAG-principes:

* Waarneembaar: Alt-teksten en kopstructuur.

* Bedienbaar: Navigatie moet met toetsenbord werken.

* Begrijpelijk: Inhoud moet in logische blokken zijn geschreven.

* Robuust: Code moet consistent zijn en zonder hacks of custom widgets.

Wat is gecontroleerd:

Kophiërarchie

Alt-teksten bij portretten

Toetsenbordnavigatie

Bevindingen
1. Kopstructuur

De pagina gebruikt een logische hiërarchie. De hoofdtekst begint met een h1, gevolgd door duidelijke h2’s voor secties. Dit helpt screenreaders structuur herkennen.

Voorbeeld in mijn code:

`<h1>Over ons</h1>`
`<h2>Dagelijks Bestuur</h2>`

2. Alt-teksten voor profielfoto’s

Alle portretfoto’s zijn voorzien van korte en reelevante alt-teksten. Dat sluit aan bij WCAG 1.1.1.

Voorbeeld:

`<img src="./fotos/roland.png" alt="Portret van Roland van der Poel">`



WCAG 3.1.1 vereist dit zodat screenreaders de juiste uitspraak gebruiken.

4. Navigatie en focus

De navigatie is identiek aan andere pagina’s. De bediening via het toetsenbord werkt, maar ook hier ontbreekt een duidelijke visuele focus. Dat is verplicht onder WCAG 2.4.7.

Aanbevolen fix:

:focus {
  outline: 2px solid #000;
  outline-offset: 4px;
}

📘 WCAG-Wiki — Contactpagina
Doel van deze pagina

Bezoekers kunnen via deze pagina een vraag stellen of feedback geven. Het formulier moet daarom 100% toegankelijk zijn.

Relevante WCAG-principes

Waarneembaar: Labels en velden moeten helder zichtbaar zijn.

Bedienbaar: De gebruiker moet elk veld kunnen bereiken via het toetsenbord.

Begrijpelijk: Labels moeten duidelijk zijn en foutmeldingen moeten helder aangeven wat misgaat.

Robuust: Formulierelementen moeten correct gecodeerd zijn.

Wat is gecontroleerd

Labels bij invoervelden

Autocomplete

Focusvolgorde

Knop-toegankelijkheid

Error-handling

Bevindingen
1. Labels en velden

De huidige inputs missen expliciete labels. Dat is een probleem onder WCAG 1.3.1 en 3.3.2.

Oplossing:

<label for="naam">Naam</label>
<input id="naam" name="naam" autocomplete="name" required>

<label for="email">E-mail</label>
<input id="email" name="email" type="email" autocomplete="email" required>

2. Autocomplete

WCAG 1.3.5 beveelt gestandaardiseerde autocomplete-waarden aan. Hiermee kunnen browsers en hulpmiddelen velden automatisch invullen.

3. Focusvolgorde

De focusvolgorde is logisch: naam → e-mail → bericht → verzendknop.
Maar zonder zichtbare focus is onduidelijk waar iemand staat. Dit is in strijd met WCAG 2.4.7.

4. Foutmeldingen

Er is geen toegankelijke foutmelding wanneer een gebruiker bijvoorbeeld een verkeerd e-mailadres invult. WCAG 3.3.1 en 3.3.3 vereisen duidelijke fouten.

Aanbevolen aanpak:

<p id="email-error" class="error" aria-live="polite"></p>


En in JavaScript:

if (!email.validity.valid) {
  errorBox.textContent = "Vul een geldig e-mailadres in.";
}

📘 Conclusie van de WCAG-Wiki

De site scoort goed op structuur, semantiek en taalgebruik. De grootste winst zit in:

zichtbare focus-stijlen

skiplink toevoegen

formuliervelden verbeteren

linkteksten specifieker maken

Door deze punten aan te pakken, beweeg je richting volledige conformiteit met WCAG 2.2 niveau AA.