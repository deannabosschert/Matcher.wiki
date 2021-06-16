# Onderwerp: Dating-app
## Concept

Een user matcht met andere users op basis van gegeven data.

In dit geval; de lievelingskleur!
Hoe top zou het zijn als je later een perfect op elkaar afgestemd interieur hebt??

De user wordt gematched met een andere user op basis van het kleurenpalet; iemand met een complementaire kleur, wordt gematched.
Dit gebeurt middels een soort if/else structuur waarbij er prioriteiten worden gesteld tussen best passende kleursoorten.


## API
Hierbij wordt gebruikgemaakt van de Color API: http://www.thecolorapi.com/docs#colors-color-identification-get

Er wordt een call gedaan met de lievelingskleur, waarna er een aantal kleursoorten worden ontvangen.

De gegevens van de opgegeven kleur kunnen met `id` worden opgehaald:

```json
{hex: {…}, rgb: {…}, hsl: {…}, hsv: {…}, name: {…}, …}
XYZ: {fraction: {…}, value: "XYZ(46, 59, 92)", X: 46, Y: 59, Z: 92}
cmyk: {fraction: {…}, value: "cmyk(84, 21, 0, 12)", c: 84, m: 21, y: 0, …}
contrast: {value: "#000000"}
hex: {value: "#24B1E0", clean: "24B1E0"}
hsl: {fraction: {…}, h: 195, s: 75, l: 51, value: "hsl(195, 75%, 51%)"}
hsv: {fraction: {…}, value: "hsv(195, 84%, 88%)", h: 195, s: 84, v: 88}
image: {bare: "http://www.thecolorapi.com/id?format=svg&named=false&hex=24B1E0", named: "http://www.thecolorapi.com/id?format=svg&hex=24B1E0"}
name: {value: "Cerulean", closest_named_hex: "#1DACD6", exact_match_name: false, distance: 356}
rgb: {fraction: {…}, r: 36, g: 177, b: 224, value: "rgb(36, 177, 224)"}
```

Maar waar we meer in geïnteresseerd zijn is het bij behorende schema om zo de matchende kleuren te bepalen:

```json
{mode: "monochrome", count: "1", colors: Array(1), seed: {…}, image: {…}, …}
colors: [{…}]
count: "1"
image: {bare: "http://www.thecolorapi.com/scheme?format=svg&named=false&hex=24B1E0&mode=monochrome&count=1", named: "http://www.thecolorapi.com/scheme?format=svg&hex=24B1E0&mode=monochrome&count=1"}
mode: "monochrome"
seed: {hex: {…}, rgb: {…}, hsl: {…}, hsv: {…}, name: {…}, …}
```

Er wordt aan de hand van de kleuren die uit het schema voortkomen, een prioriteitenlijst van matches opgesteld.
Eerst wordt er gezocht naar een ander account in de database met volledig overeenkomende nummers, daarna wordt gecheckt op overkoepelende kleur (groen, rood etc).

De al gematchte users worden eruit gefilterd.
