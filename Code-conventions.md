# Code conventions

## Filenames
De naming van de files hebben we als volgt onderverdeeld:      
* Codefiles (js, html etc): `kebab-case`       
* Bestanden met content/data, zoals een image of json-bestand: `snake_case`      
* Functies en variabelen: `camelCase`      
* 'Grote'/exportfuncties: `PascalCase`      

#### Functions
Ex/imported 'main' functions: `function CleanThisThing()`

#### Variables
Variable names: `someThingsAndStuff`


## SCSS
Hebben we verdeeld onder de modules:      
* CSS Reset      
* Variables      
* Typography      
* Layout      
* Index (om ze te bundelen)      

Daarbinnen houden we de structuur/volgorde volgens SMACCS aan; eerst de 'Base' bestaande uit de elementselectoren, dan de 'Layout' bestaande uit de class-selectors, dan de specifiekere zaken zoals een backToTop-button, dan 'Animations' voor het geval we wat bewegend moois weergeven op onze webpagina.

# 👍🏽 Best practices
Dit is een klassiekertje qua zelf samengestelde guidelines en heb ik al eens eerder gedeeld in repo's maar het blijft worth sharing:

* Work in branches, even if it's a one-man project. It helps staying focused on one feature until it's finished, and keeps your from doing 10 different things at the same time. Saves you merge conflicts, too. In this project you can only collaborate via Pull Requests anyways, so branches are mandatory.
* ^ also helps with 'closing' a feature, so you are more likely to move on to the next. Too little time, too much ideas.
* Commit early, commit often.
* Make single-purpose commits, following our commit guidelines
* Always fix your .gitignore-contents asap; node_modules or the like won't ever be pushed that way.
* Styling comes last. It's gonna change anyways so most of the time, it's better to fix the technical stuff first.
* Don't use declarations in the global scope.
* Start your project with writing down the future function names (pre-actors, basically).
* Google, google, google. 99% of the time, it'll get you to the solution of your problem.
* Set timers for solving problems that aren't super relevant in the current sprint but you do would like to work on; 25 mins tops, otherwise you'll be stuck with this for too long.
* Make an actor diagram halfway through, it's a great reminder to refactor the code.
* Explicitly limit the scope of your functions
* Remember that most problems/features that have to do with the UI, can be fixed with mainly CSS.
* Do not use .innerHTML
* If there's an error, walk through your code from the top/beginning; explain it to your rubber ducky and state where certain data is passed.
* Implement useful error handling.