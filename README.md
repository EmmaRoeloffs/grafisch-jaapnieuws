# Jaap Nieuws

A Dutch-language news website built with HTML, CSS, and vanilla JavaScript. This project is a browser-based demo with a news feed, article pages, search, reader accounts, and a journalist editor.

## Run Locally

You need a modern browser and any static HTTP server. No build step is required. Choose one of the following options:

### Python 3

```powershell
python -m http.server 8000
```

Open <http://localhost:8000/>. Stop the server with `Ctrl+C`.

### Node.js

With Node.js and npm installed, run:

```powershell
npx serve . --listen 8000
```

Allow npm to download `serve` if prompted, then open <http://localhost:8000/>. Stop the server with `Ctrl+C`.

### Editor Web Servers

- **VS Code:** install the Live Server extension, open the repository folder, and set `liveServer.settings.port` to `8000` in VS Code settings. Right-click `index.html` and choose **Open with Live Server**.
- **IntelliJ IDEA:** right-click `index.html` and choose **Open in Browser**. Use the HTTP URL provided by the IDE; its built-in server may use a different port.

The port belongs to the server, not the website. This project has no `.env` file and does not read environment variables. To switch an existing Python server from 8888 to 8000, stop it with `Ctrl+C` and restart it using the command above. Run only one server on port 8000 at a time.

Use the HTTP server rather than opening HTML files directly so the site can load its JSON data.

## Static Hosting

The site can also be hosted on a static hosting service such as GitHub Pages or Netlify. Publish the contents of `grafisch-jaapnieuws` with `index.html` at the site root; no build command or backend is required. Local development server ports do not apply to the hosted URL. Accounts and locally created articles still remain in each visitor's browser rather than being shared through the hosting service.

## Demo Login

Open <http://localhost:8000/pages/login.html> (or `pages/login.html` on your chosen server) and use:

| Field | Value |
| --- | --- |
| Email | `journalist@jaapnieuws.com` |
| Password | `password123` |

The login page initializes this demo journalist account. Other accounts can be created using **Registreer** on the same page.

If login fails, refresh with `Ctrl+F5` and enter the credentials again without extra spaces. An incognito window can help check whether existing browser data is involved.

## Project Structure

## Verantwoording grafisch ontwerp

### Bestandsformaten en beeldbewerking

De twee meegeleverde nieuwsfoto's worden als JPEG gebruikt. Dit formaat is geschikt voor foto's met veel kleuren en details en maakt de bestanden kleiner dan de oorspronkelijke PNG's. De exports gebruiken JPEG-kwaliteit 85 en behouden de resolutie van 1920 × 1080 pixels. De originele PNG-bestanden blijven beschikbaar als bronmateriaal.

| Nieuwsfoto | Origineel (PNG) | Webversie (JPEG) | Besparing |
| --- | ---: | ---: | ---: |
| AutoTerWatere | 2.450.155 bytes | 288.478 bytes | 88,2% |
| NaJarenDalen | 3.322.392 bytes | 369.417 bytes | 88,9% |

Het logo, de zoek- en uploadiconen en de advertenties blijven PNG. PNG bewaart scherpe randen en tekst zonder compressieartefacten en ondersteunt transparantie. De terugpijl is een SVG in de CSS en blijft daardoor scherp bij schalen.

De foto's worden in de interface met vaste beeldverhoudingen en `object-fit: cover` passend uitgesneden, zonder ze uit te rekken. Deze uitsnede gebeurt tijdens de weergave; de bronfoto blijft intact. Afgeronde hoeken verbinden de beelden visueel met de nieuwskaarten. Voor advertenties zijn afzonderlijke bestanden voor mobiel en desktop geïntegreerd.

### Toegepaste ontwerptechnieken

Alle links en knoppen geven feedback bij hover en indrukken. Bij hover wordt de tekst blauw (`#2F6BFF`); gevulde knoppen krijgen daarbij een witte achtergrond zodat de blauwe tekst leesbaar blijft. Knoppen komen bij hover 2 pixels omhoog; klikbare nieuwskaarten 3 pixels, met een blauwe rand en sterkere schaduw. Bij indrukken worden elementen licht verkleind. Primaire acties gebruiken de active-kleur `#2F612C`; overige elementen worden donkerder met een helderheidsfilter. Tekstlinks krijgen waar passend een onderstreping. Toetsenbordgebruikers zien een groene focusrand. Disabled-knoppen zijn uitgesloten van deze effecten. Hovereffecten gelden alleen voor apparaten die hover ondersteunen; bij een voorkeur voor minder beweging vervallen de transities en verplaatsingen.

- **Visuele hiërarchie:** het hoofdartikel heeft een groter beeld en grotere titel dan de overige nieuwskaarten.
- **Huisstijl en herhaling:** groen en goud keren terug in merknaam, koppen, knoppen en accenten. Kaarten delen dezelfde randen, afrondingen en schaduwen.
- **Typografie:** Arial, verschillende tekstgroottes, vetgedrukte koppen en kleine categorielabels onderscheiden de soorten informatie.
- **Witruimte en uitlijning:** CSS Grid, Flexbox en vaste tussenruimtes ordenen de inhoud en groeperen bijbehorende onderdelen.
- **Vorm en inhoud:** nieuwskaarten, categorieën en meest gelezen artikelen ondersteunen het zoeken en scannen van nieuws. De begrensde artikelbreedte en ruime regelafstand ondersteunen langer lezen.
- **Responsive ontwerp:** mediaqueries passen kolommen, lettergroottes en advertenties aan de schermbreedte aan.
- **Visuele feedback:** hover- en focusstijlen maken interactieve elementen herkenbaar. Tijdens het indrukken krijgen primaire knoppen, de aanmaakknop, categorieknoppen in de editor en terugknoppen een donkergroene achtergrond (`#2F612C`) met witte tekst of een witte pijl. Deze active-kleur is donkerder dan het normale actiegroen (`#3F7F3B`), zodat de gebruiker direct feedback krijgt op het indrukken en de groene huisstijl behouden blijft. Uitgeschakelde knoppen krijgen deze active-stijl niet. De animatie van de donatiemelding wordt uitgeschakeld bij een voorkeur voor minder beweging.

Deze verantwoording beschrijft de aanwezige implementatie. Voor een beoordeling van het volledige ontwerpproces kunnen ook eigen schetsen, ontwerpkeuzes en screenshots op mobiel en desktop worden toegevoegd.

## Bestandsstructuur

```text
index.html       News homepage
pages/           Login, account, search, article, and editor pages
css/             Stylesheets
js/              Page behavior, authentication, and shared layout
data/            Sample articles and comments in JSON format
images/          Image assets
```

## Data and Limitations

Sample content lives in `data/`. Accounts, the current session, and newly created articles are stored in browser `localStorage`. Local changes do not update the JSON files or synchronize with other browsers or devices. Clearing site storage removes locally saved data. Use the same hostname and port to keep accessing the same browser storage.

Authentication and journalist permissions are implemented in client-side JavaScript for demonstration purposes. Passwords are stored in plain text, and the demo credentials are public. Do not use real passwords or deploy this as a secure production authentication system; that requires server-side authentication, authorization, and persistent storage.
