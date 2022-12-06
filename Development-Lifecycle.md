### Analyseren

***

Voor het analyseren van deze leertaak ben ik begonnen met het doornemen van onze living styleguide. Ik wou bijvoorbeeld weten welke corps en interlinie ik moest aannemen voor mijn headings en ik ben gaan kijken naar de buttons, want die had ik ook nodig in mijn website. Ook heb ik onderzoek gedaan hoe ik mijn nieuwe ontwerp goed responsive kan maken.

### Ontwerpen

***

De ontwerpfase heb ik in deze opdracht overgeslagen, omdat ik alleen in de eerste container de indeling heb aangepast en voor de rest waren het alleen kleuren en titels die ik moest gaan veranderen, zodat mijn website overheen kwam met de nieuwe living styleguide. 

* [Check hier de styleguide](https://tolga1999.github.io/look-and-feel-living-styleguide/)

### Bouwen

***

**Custom Properties**

Ik ben begonnen met het verwijderen van een aantal codes in mijn HTML, want dit paste niet meer bij de nieuwe huisstijl.  Ik heb een nieuwe header gemaakt en de home-pagina aangepast. Ook heb ik in mijn CSS-bestand mijn custom properties toegevoegd. Dat heb ik gedaan op onderstaande manier;
```css
     :root {
     --primary-color-green: #4E7141;
     --secundary-color-orange: #F26F21;
     --secundary-color-bleu: #333467;
     }
```

**Container Queries**

Door de interessante les van Krijn ben ik het een en ander te weten gekomen van container queries, Ik heb er alleen nog niet voor gekozen om het te gebruiken, omdat ik het nog niet nodig heb gehad. 


Ook wou ik graag een pop-up form maken voor het aanmelden van je stekje. Dit wou ik hebben op de home-pagina. Voor het maken van deze pop-up heb ik JavaScript gebruikt. Zie hieronder welke code ik hiervoor gebruikt heb;

**Pop Up Form**

```js
     function openForm() {
     document.getElementById("stekje-aanmelden").style.display = "block";
     }
  
     function closeForm() {
     document.getElementById("stekje-aanmelden").style.display = "none";
     }
```
![voorbeeld-popupform](https://user-images.githubusercontent.com/112861375/205625425-b6ca1dd6-e3f2-4b17-a03b-8e5478a632e5.png)


### Integreren

***

* Ik heb alle veranderingen gepusht naar GitHub en de pagina staat online via GitHub Pages.

* Ik heb de link van de website naar de opdrachtgever gestuurd, zodat ze live mee kunnen kijken naar mijn aanpassingen.


### Testen

***

* Voor het testen heb ik mijn website geopend via de directe link om te kijken of alles werkt.
* Ik heb mijn website geïmplementeerd met mijn klasgenoten en de opdrachtgever.
* Ik heb de link geopend op verschillende schermen, zoals: mobiel, laptop en desktop.
* Ik heb de link geopend in verschillende browsers zoals: Chrome, Safari en FireFox
