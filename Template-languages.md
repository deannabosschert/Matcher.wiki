# Templating languages
Door de jaren hen heb ik een aantal uitgeprobeerd en tot de conclusie gekomen dat ze basically hetzelfde werken.

# EJS
> What is the "E" for? "Embedded?" Could be. How about "Effective," "Elegant," or just "Easy"? EJS is a simple templating language that lets you generate HTML markup with plain JavaScript. No religiousness about how to organize things. No reinvention of iteration and control-flow. It's just plain JavaScript.

EJS was de eerste server-side templating language die ik gebruikte, nadat het aan mij in het CMD-vak Backend werd geïntroduceerd in 2017.
Het staat voor Embedded Javascript Scripting.

Het maakt gebruik van de basic HTML/JS syntax in combinatie met `<% %>`- template tags

```ejs
let ejs = require('ejs');
let people = ['geddy', 'neil', 'alex'];
let html = ejs.render('<%= people.join(", "); %>', {people: people});
```

# Liquid
> LiquidJS is a simple, expressive, safe and shopify compatible template engine in pure JavaScript.

Na gebruik van static site generator Eleventy, ben ik overgestapt op Liquid.
Het maakt gebruik van twee dingen; tags en outputs.

- Tags. A tag consists of a tag name and optional arguments wrapped between {% and %}.
- Outputs. An output consists of a value and a list of filters, which is optional, wrapped between {{ and }}.

```liquid
{{ username | append: ", welcome to LiquidJS!" | capitalize }}
{% assign foo = "FOO" %}

{% if foo == "FOO" %}
    Variable `foo` equals "FOO"
{% else %}
    Variable `foo` not equals "FOO"
{% endif %}
```

# Handlebars
> Minimal templating on steroids. It uses a template and an input object to generate HTML or other text formats. Handlebars templates look like regular text with embedded Handlebars expressions.


Het maakt gebruik van `{}`-expressions en block-helpers.


```hbs
<!-- Include Handlebars from a CDN -->
<script src="https://cdn.jsdelivr.net/npm/handlebars@latest/dist/handlebars.js"></script>
<script>
  // compile the template
  var template = Handlebars.compile("Handlebars <b>{{doesWhat}}</b>");
  // execute the compiled template and print the output to the console
  console.log(template({ doesWhat: "rocks!" }));
</script>
```


## Handlebars #2
> src: reiniervanlimpt
### handlebars templating
[package](https://www.npmjs.com/package/handlebars)
I am using Handlebars as my templating engine, this is used to display dynamic data as well as render some blocks conditionally or as a partial.
Partials of my application are:
* Header
* Login Form
* Footer
these are loaded into my HTML(HBS) files using `{{> header}}` `{{> loginform}}` `{{> footer}}`

Ive also found out that i can use handlebars helpers to improve the conditional rendering of my data based on which data is present in the object, for example:
I can pass a ifEquals helper as a parameter in the res.render function which allows me to check for states passed from the server/session.


```javascript
helpers: {
            ifEquals: function(arg1, arg2, options) {
              return (arg1 == arg2) ? options.fn(this) : options.inverse(this)
            }
          },
activePage: req.session.currentPage,

```

> I can use this helper to pass a state such as `session.currentpage` to add a highlight to the page navigation:
> `<a {{#ifEquals currentpage "mymatches"}} class=active {{/ifEquals}} href="/matches">`
> This adds a class (active) to the navigation item if whats stored in currentpage equals to "mymatches"
> i can also use it to render a select dropdown to set the select value upon rendering like:

```javascript
<select>
    <option {{#ifEquals cuisine "chinese"}} selected {{/ifEquals}} value="chinese">Chinese</option>
    <option {{#ifEquals cuisine "italian"}} selected {{/ifEquals}} value="italian">Italian</option>
</select>
```

## Handlebars #3
> src: danielvandervelde

I have used Jade, [EJS](https://github.com/DanielvandeVelde/browser-technologies-1920/blob/master/tutorial/tutorial.md) and [Pug](https://github.com/bazottie/strvct) before.  
Handlebars I had heard a lot about but not really used before.  
This would be the perfect opportunity to try it out and learn how it works.  

## Setting up
Using `npm install express-handlebars` I installed handlebars.  
I of course set this as templating engine by using:
```js
const express = require("express");
const exphbs = require("express-handlebars");
const app = express();

app.engine('handlebars', exphbs());
app.set('view engine', 'handlebars');
```

I later changed the second line to change the `.handlebars`-file extension to `.hbs` and adding herlpers.  
So it became:  
```js
const express = require("express");
const exphbs = require("express-handlebars");
const app = express();

app.engine(
  ".hbs",
    exphbs({
      helpers: require("./helpers/handlebars.js"),
      extname: ".hbs",
    })
);
```

## Expressions

Variables can be used inside the handlebars template by passing them to the template and using:  
`{{variablename}}`   
Objects and adn the value of their keys can be reached in the same way:   
`{{ObjectName.ObjectKey}}`

Pasting raw characters can be done with 3 braces/curly brackets: `{{{variable}}}`  
Or html-escaped by using two: `{{variable}}`  

I also use the `if` syntax, I used the `each` but later created a helper for that part of the template.  
A combined example of this is:  
```js
//Array example
const users = [
  {
    name: "Arthur",
    hasPet: true,
    petName: "Spot"
  },
  {
    name: "Betty",
    hasPet: false,
  }
]
```

```hbs
//Template example
{{#each users}}
  {{name}}
  {{#if hasPet}}
    {{name}} their pet: {{petName}}
  {{/if}}
{{/each}}
```

```
Output example:

Arthur
Arthur their pet: Spot
Betty
```


## Helpers

Helpers are used to implement certain functionalities that Handlebars itself does not have.    
It uses almost the same syntax as normal Handlebars expressions.   
For example: `{{{helperFunctionName parameter1 parameter2}}}`   
A helper can be created within a route or function to use, I personally use a different helperfile that I have declared.  
I find that to be cleaner.  

Example of a helper:
```js
const createLink = (link, text) => {
return `<a href="${link}">text</a>`
}
```
Example of template:
```hbs
{{{createLink "https://www.google.com" "Google website"}}}
```
