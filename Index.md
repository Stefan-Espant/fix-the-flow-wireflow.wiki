## Analyseren

De user story die ik heb uiteindelijk heb gekozen voor mijn wireflow luid alsvolgt:
> Als organisatie wil ik feedback kunnen geven op de tool, zodat de tool zonnodig verbeterd kan worden.

[Link naar het Github Projects bord](https://github.com/fdnd-agency/vervoerregio-amsterdam/issues/6)

## Ontwerpen

Omdat ik moeite had met een wireflow opzetten, ging ik een stap terug en zette ik eerst een flowchart op.

<img width="330" alt="Schermafbeelding 2022-12-06 om 11 32 16" src="https://user-images.githubusercontent.com/89298385/205887584-aaffa1fc-b4e4-4298-b9fa-0536011fdb9d.png">

In de eerste instantie had ik een `flow` gemaakt die een zoekfunctie liet weergeven, alleen moest de `wireflow` aansluiten op een `userstory`. In de `Github Projects` omgeving staan die opgesteld behalve een die de wens van een zoekbalk mogelijk maakt. Tevens biedt de browser een mogelijkheid aan om om te zoeken naar woorden op de pagina. Deze functie zit verstopt en kan door de toetscombinatie `⌘ cmd + f` worden ingeroepen. Ik liet deze `wireflow` achterwege en begon met een bestaande section: de `feedback section` in de `footer`. 

<img width="1080" alt="Schermafbeelding 2022-12-06 om 11 16 46" src="https://user-images.githubusercontent.com/89298385/205887704-3fb93d2f-068c-4356-91af-f13c40d67663.png">

Dus begon ik met een nieuwe `flow`. Dit component had ik al gecodeerd en ontwikkeld, dus werkte ik met tegenwerkende kracht dit uit.
Deze feedback `section` biedt de mogelijkheid om een reactie te geven hoe de website is. Ik maakte eerst het `layout` op en de verschillende states hoe een `button` reageert op een move. De `:focus` verduidelijkte de expressie van de emotie in de `button`

<img width="960" alt="Schermafbeelding 2022-12-06 om 11 16 55" src="https://user-images.githubusercontent.com/89298385/205888126-dbfa2ea6-9ede-412e-a12c-0e142abb9c0e.png">

Tot slot bracht ik een `move` toe en beschreef ik per frame wat er gebeurt of welke functie word uitgevoerd.

<img width="960" alt="Schermafbeelding 2022-12-06 om 12 01 36" src="https://user-images.githubusercontent.com/89298385/205894336-515ce41a-79c3-4218-b74e-f60372c0d463.png">

## Testen

Nadat ik mijn schets af had, haalde ik mijn medestudenten Michelle en Tessa erbij voor feedback. 
Zij vonden mijn wireflow duidelijk en gaven als feedback per emotie of er nog verder iets van `gamification` gebruikt kon worden. Wat als er confetti aan de buitenkanten van de `viewport` te voorschijn zou komen als de gebruiker een blije smiley geeft?

