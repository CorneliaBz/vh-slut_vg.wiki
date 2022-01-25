# Välkommen till Gitty Café wiki!
Här är din handbok för vidareutvecklingen av Gitty Café.

### Övergripande regler
Nya html sidor ska följa samma struktur och kod som tidigare sidor. <br>
Samma textfärger, rubrikstorlekar och fonter ska också användas för att fortsätta hålla ett enhetligt tema. 

## Verktyg
Hemsidan är skapad med:
* HTML5
* CSS3
* Visual Studio Code version 1.63.2

## Mappnavigation
Alla stylesheets ligger i mappen **css**. <br>
Alla bilder ligger i mappen **img**

## Styling

### Font
All brödtext skrivs med fonten **Helvetica**. <br>
Alla rubriker skrivs med fonten **Courier New**.

### Klasser
**.active** används endast till navigationen för att tydlig visa vilken sida användaren är på. Skapas nya sidor ska .active klassen läggas på den nya sidan när den sidan är aktiv.<br> 
**.content** används till all text-innehåll som står i bodyn. 

### Imges
Alla bilder i projektet ska ha:
* En transparent bakgrund
* Opacity på 80%
* Filformatet .png

### Färgschema
Följande hex-koder måste fortsätta användas. <br>
Om ett nytt element skapas som inte finns med i listan nedan ska färgen anpassas så bra som möjligt efter de redan existerande färgerna.

- Header 
  - <img src="https://www.colorhexa.com/dbf2ff.png" height="20" width="20"/> #dbf2ff - Background-color
- Navigation
   - <img src="https://www.colorhexa.com/bcdcf8.png" height="20" width="20"/> #bcdcf8 - Background-color
   - <img src="https://www.colorhexa.com/7690ca.png" height="20" width="20"/> #7690ca - < a > text color
   - <img src="https://www.colorhexa.com/0f1b4f.png" height="20" width="20"/> #0f1b4f - < a > text color active
- Body
  - <img src="https://www.colorhexa.com/f1eee0.png" height="20" width="20"/> #f1eee0 - Background-color 
  - <img src="https://www.colorhexa.com/a8a055.png" height="20" width="20"/> #a8a055 - < h > text color
  - <img src="https://www.colorhexa.com/868151.png" height="20" width="20"/> #868151 - < p > text color
- Footer
  - <img src="https://www.colorhexa.com/acad88.png" height="20" width="20"/> #acad88 - Background-color
  - <img src="https://www.colorhexa.com/2e3013.png" height="20" width="20"/> #2e3013 - < p > text color