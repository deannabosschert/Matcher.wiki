Een korte en daarna verder uitgewerkte brainstorm betreft de gewenste functionaliteiten in een datingapp.

# URL
## Algemeen
(De gebruiker moet:)
* Kunnen inloggen - Must have
* De app (deels) kunnen gebruiken zonder in te loggen - Must have
 ^aan de hand hiervan al kunnen zien wat de app inhoudt
* Een account aan kunnen maken - Must have
* Een account kunnen verwijderen - Must have
* De gebruiker hoeft zijn/haar profiel maar deels in te vullen - Should have
* Andere gebruikers kunnen blokkeren - Must have
* (Kunnen unmatchen - Must have)
* Interesses aan kunnen geven - Must have
* (Profiel)foto’s kunnen uploaden - Must have
* Randvoorwaarden (vereisten, bijv ik zoek per se een man/vrouw) aan kunnen geven - Must have
* Kunnen matchen met andere gebruikers - Must have
* Kunnen chatten met andere gebruikers - Must have
* Het gebruik van de app als laagdrempelig beschouwen
* Overal de app kunnen gebruiken
* Op verschillende devices de site kunnen gebruiken (responsive)
* Een overzicht kunnen zien van openstaande chats
* Het gebruik van de app als een leuk iets ervaren
* Leeftijdsrestrictie in kunnen stellen -  Should have
* Platform-agnostisch

## Specifieker
(De gebruiker moet:)
* Inzicht kunnen krijgen in wat er met zijn data gebeurt
* Op naam kunnen zoeken (?)
* Zelf de controle hebben over hoe hij matcht met anderen
* (Push)meldingen kunnen ontvangen over een nieuwe chat
* (Push)meldingen kunnen ontvangen over een nieuwe match
* Zijn matches kunnen filteren op locatie (plaats)
* Zijn matches kunnen sorteren op locatie (afstand)
* Taal in kunnen stellen (van de app zelf)
* De spreektaal in kunnen stellen
* Kunnen matchen binnen specifieke(re) categorieën
* Kunnen matchen op basis van algehele informatie

## Afvragen:
Kwantiteit vs kwaliteit



# Scenarios
These are some of the requirements for Matcher.
These requirements are created out of the Job stories I've created.
They're in no specific order and mostly focus on the core-functionalities.
More scenarios will be added when more functionalities seem reasonable, when functionalities need to be split up into smaller scenarios, or when functionalities are implemented and things like error- and loading states need to be added.

Scenario: User wants to sign up to Matcher
Given: the user is not yet registered on Matcher
When: the user enters his chosen username
And and enters a password
Then he should be registered and redirected to his profile

Scenario: User wants to log in
Given: the user is registered on Matcher
When: the user enters his username
And and enters the correct password as his password
Then he should be logged-in and redirected to the homepage

Scenario: User wants to log out of their account
Given: the user is logged in on Matcher
When: the user clicks the log-out button
Then he should be logged-out and redirected to the homepage

Scenario: User wants to update their profile information
Given: the user is logged in on Matcher
When: the user clicks to edit their profile
Then he should be able to edit fields on their profile

Scenario: User wants to find other users
Given: the user is logged in on Matcher
When: the user looks for matches
Then he should see a list of other users fitting his criteria

Scenario: User wants information on a specific user
Given: the user is logged in on Matcher
When: the user choses a user from the list of matches
Then he should see the profile of the chosen user with detailed information


src: danielvandervelde