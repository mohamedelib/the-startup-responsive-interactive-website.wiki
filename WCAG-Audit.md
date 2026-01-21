# In deze issue ga ik de pagina testen op toegankelijkheid.



*Contrast checken van knoppen/huisstijl.

*Tabben door de pagina.

*Alt teksten checken op goede benaming

*Lighthouse toegankelijkheids test uitvoeren

## Lighthouse test resultaat:

<img width="613" height="150" alt="image" src="https://github.com/user-attachments/assets/11c0ec10-e13d-493a-b261-e70a4d50f78a" />

## Toegankelijkheid

<img width="640" height="236" alt="image" src="https://github.com/user-attachments/assets/98121670-95a1-40bd-a692-894512887878" />


Handmatige tests:

<img width="643" height="271" alt="image" src="https://github.com/user-attachments/assets/b8d83591-cc16-485e-90dc-dd020aa3c767" />


* Interactive controls are keyboard focusable

Alle knoppen en invoervelden zijn bereikbaar met het toetsenbord. Je kunt met Tab door de pagina navigeren. Dit is belangrijk voor mensen die geen muis gebruiken.

* Interactive elements indicate their purpose and state

Knoppen en toggles laten duidelijk zien wat ze doen en of ze aan of uit staan. Labels zijn gekoppeld aan inputs. Dit helpt screenreadergebruikers.

* The page has a logical tab order

De volgorde van tabben volgt de logische leesvolgorde van de pagina. Je springt niet onverwacht heen en weer. Dit maakt navigatie voorspelbaar.

* Visual order on the page follows DOM order

Wat je ziet komt overeen met de volgorde in de HTML. Hierdoor klopt de leesvolgorde voor screenreaders en toetsenbordgebruikers.

* User focus is not accidentally trapped in a region

Je kunt altijd verder navigeren en vastlopen gebeurt niet. Er zijn geen onderdelen waar de focus blijft hangen. Dit is belangrijk voor gebruiksvriendelijkheid.

* The user’s focus is directed to new content added to the page

Wanneer nieuwe content verschijnt zoals bij het openen van details wordt de focus logisch verplaatst. 

* HTML5 landmark elements are used to improve navigation

De pagina gebruikt header nav main en footer. Screenreaders kunnen hierdoor snel door de pagina springen.

* Custom controls have associated labels

Aangepaste knoppen en schakelaars hebben duidelijke labels. Elk input element is gekoppeld aan een label. Screenreaders kunnen hierdoor correct uitleggen wat het element doet.
