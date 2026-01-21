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


Resultaat tabben door navigatie

https://github.com/user-attachments/assets/4522bdef-98e9-4526-bc97-886fe910074c



## Color contrast test
Voor deze website ga ik een color contrast test uitvoeren. Ik controleer het contrast tussen tekst en achtergrond. Dit doe ik voor gewone tekst knoppen links en andere interactieve elementen. Het doel is om te zorgen dat alles goed leesbaar blijft voor iedereen. De resultaten gebruik ik om kleuren aan te passen waar nodig volgens de toegankelijkheidsrichtlijnen.

Resultaten:

Savemessage

<img width="553" height="56" alt="image" src="https://github.com/user-attachments/assets/73cd5e92-7a32-4d74-8d72-21a125515d72" />

<img width="555" height="429" alt="image" src="https://github.com/user-attachments/assets/a88d298c-4452-46c9-8930-5dfa8eec688d" />

De save message haalt de color contrast test!

Header 

<img width="462" height="50" alt="image" src="https://github.com/user-attachments/assets/d6ba0926-52e2-4192-87f9-acfd144f0ac7" />

<img width="559" height="378" alt="image" src="https://github.com/user-attachments/assets/ce28ce26-b79e-4621-be4c-111dd07af114" />

De a elements halen net niet de AAA normal. Dit heeft ruimte voor verbetering!

Guest button

<img width="172" height="49" alt="image" src="https://github.com/user-attachments/assets/7b680b7b-9152-4bd3-9b04-c618f3528795" />


<img width="569" height="428" alt="image" src="https://github.com/user-attachments/assets/950f6004-77a1-4bb3-8237-4baca6305ae8" />

De guest button haalt net niet de AAA normal. Dus deze heeft ook ruimte voor verbetering.

Normale tekst

<img width="581" height="425" alt="image" src="https://github.com/user-attachments/assets/b99430b2-7f31-4db6-8774-654936d5875b" />

De normale tekst voldoet de WCAG normen!

Footer 

<img width="430" height="88" alt="image" src="https://github.com/user-attachments/assets/be96ef09-4e0c-48c7-8fde-694ea24a4737" />


<img width="587" height="422" alt="image" src="https://github.com/user-attachments/assets/895f5537-e539-471a-844a-b9b66120aae1" />


De footer haalt de color contrast test!





