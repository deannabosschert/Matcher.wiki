# JAMstack
JAM staat voor JavaScript, API & Markup.     

> "A modern web development architecture based on client-side JavaScript, reusable APIs, and prebuilt Markup"
— Mathias Biilmann (CEO & Co-founder of Netlify).

## EJS (templating)
EJS  
> It is a Rich Powerful language with block inheritance, autoescaping, macros, asynchronous control, and more. Heavily inspired by jinja2. It supports all modern browsers.

Ik heb eerst hiervoor gekozen aangezien we daarmee ooit het vak ingestapt zijn.
Dat was alleen wel flinke tijd geleden; inmiddels maak ik vaker gebruik van Liquid in static site generating.
Dit heb ik so far alleen nog niet in een serverside-omgeving gebruikt zoals nu, dus leek het mij wel interessant om wat nieuws hierin te leren. Het was even puzzelen maar ging prima!

Toen we met het Dream Team besloten het project in Handlebars te doen, ben ik daarop overgestapt.
## SCSS
We gebruiken SCSS als preprocessor van CSS; hiermee kunnen we onze css netter opdelen in modules, op nettere wijze variabelen gebruiken en kunnen we wel één gestructureerde `styles.css`-file enjoyen.

> Sass is an extension of CSS3, adding nested rules, variables, mixins, selector inheritance, and more. It's translated to well-formatted, standard CSS using the command line tool or a web-framework plugin.

## Heroku (deploy)
We gebruiken momenteel Heroku om de website mee te hosten.

> Public webpages hosted directly from your GitHub repository. Just edit, push, and your changes are live.


## Database
We maken gebruik van MongoDB als databasehosting.


### express-session
> src: reiniervanlimpt

[package](https://www.npmjs.com/package/express-session)
Session allows for the users state to be saved server side, this session is assigned to users in the login part of my application.
I also use the session to store states of the user or example,
The user enters a registered state when being redirected to the home page through the registration process 
```javascript
req.session.registered = true
``` 
> This state is used to render conditional data which in this case is the login screen being shown.
`{{#if registered}} {{else}} hidden {{/if}}">`




