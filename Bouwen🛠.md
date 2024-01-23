# Darkmode / Lightmode -- JavaScript
Ik heb een dark/light mode ingebouwd doormiddel van Javascript. Als je op de knop drukt verandert de site naar een dark of lightmode.

## HTML
Ik heb bij mijn navbar een button toegevoegd met de naam "Donker"

```HTML
            <nav>
                <a href="#what" class="nav-link">b-RAIN</a>
                <a href="#about" class="nav-link">Wat is b-RAIN?</a>
                <a href="#why" class="nav-link">Waarom</a>
                <button class="navButton" id="navButton">Donker</button>
            </nav>
```
_Zoals je ziet heeft de button de naam Donker en heeft hij de id "navButton"_

## JS

Mijn JS zorgt er voor wanneer je op de knop drukt dat mijn body en sections veranderen tussen 2 classes (de normale en de donkere thema).
```JS
 document.getElementById("navButton").addEventListener("click", function() {
    var btn = document.getElementById("navButton");

    //Controleer of de huidige tekst 'Donker' is
    if (btn.innerHTML === "Donker") {
        //Als het donker is, verander het naar 'Licht'
        btn.innerHTML = "Licht";
    } else {
        //Als het niet donker is (dus licht), verander het naar 'Donker'
        btn.innerHTML = "Donker";
    }
  });

  //Klik bij button met id: "navButton" wordt deze functie uitgevoerd
    document.getElementById("navButton").addEventListener("click", function() {
      //Alle sections selecten en een variabele aan geven
      var sections = document.querySelectorAll("section");

      //Alle sections togglen tussen 2 classes
      sections.forEach(function(section) {
        section.classList.toggle("darktextcontainer");
        section.classList.toggle("textcontainer");
      });
    });

  //Klik bij button met id: "navButton" wordt deze functie uitgevoerd
    document.getElementById("navButton").addEventListener("click", function() {

      //Body ook selecten en een variabele aan geven
      var body = document.body;
      //Body ook toggelen tussen 2 classes
    body.classList.toggle("darkbody");
    body.classList.toggle("body");
  });
});
```
Wat ik hierboven heb gedaan is een eventListener te gebruiken bij een click event op de knop met de ID: "navButton" zodra er wordt geklikt op de button zullen mijn textcontainers, en body veranderen van thema.

Daarnaast heb ik ook de tekst verandert als je in de donker thema zit verandert het tekst naar "Licht", zodat je als je weer in het lichte thema wilt het duidelijk is dat je op hetzelfde knop moet klikken. Dit werkt in beide kanten, dus verandert de tekst naar "Licht" en "Donker".

Conventies:
* Alle classes in engels
* 1 wit regel
* Spatie na propertie naam in CSS
* Kebab case gebruiken -- [Referentie Kebab case](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide/Code_style_guide/HTML#class_and_id_names)
* Fonts word gemaakt met px