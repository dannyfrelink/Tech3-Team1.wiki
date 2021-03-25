~ Tristan Varewijck

# Pre-processors and Post Processors with css
_You can use node.js to build an 'asset pipeline'. Have a look at some preprocessors like sass, postcss or anything similar and implement those into the team project._

## Pre-processors 
Een pre-processor is een programma waarmee je op een efficiënte manier css kan schrijven. Het kan namelijk voorkomen dat je veel de zelfde code typt in een project waardoor het voelt alsof je veel herhaaldelijke code schrijft. (wat vaak uiteindelijk dus ook zo is) Zo een pre-processor heeft een eigen syntax maar heeft zijn syntax die wordt 'gecompiled' tot normale css zodat browser dit ook kunnen lezen. Veel pre processors komen met extra functies die je eigenlijk alleen in programmeer talen ziet, zoals: variables, loops, functions en mixins binnen css, waardoor het voelt dat je met een programmeer taal bezig bent. 

Om te bepalen welke pre-processor het beste is heb ik de 2 populairste onderzocht en dat zijn: Sass en Stylus. 

## Sass
Sass is de oudste pre-processor die er is en zorgt ervoor dat front-end developers onder andere if/else statements, for/while/each loops en inheritance kunnen gebruiken in hun css zodat ze nog complexere styling kunnen maken. 
Binnen Sass heb je de keuze in 2 verschillende extensies namelijk: .sass en .scss. De .sass extensie gebruikt de oudere syntax van sass maar ik ook de meest gebruikte daarnaast heb je dus .scss die een nieuwere syntax gebruikt maar die niet heel veel afwijkt dus de keuze ligt echt bij jezelf. Een feitje over Sass is dat het gebouwd is met Ruby. 

Ik zal nu een aantal code blokken laten zien die het verschil tonen tussen: .sass, .scss en .css. 

**.scss**
```
$primary-color: blue;
$primary-bg: yellow;

body {
  color: $primary-color;
  background: $primary-bg;
}
```
Het gebruik van { en ; komt voor bij .scss waardoor het meer op de syntax van normale css lijkt. 
Er word gebruik van gemaakt van variables wat een functie is van sass waarmee je veel voorkomende kleuren op kan slaan en je niet telkens de hex codes hoef op te schrijven. 

**.sass** 
``` 
$primary-color: blue
$primary-bg: yellow

body
  color: $primary-color
  background: $primary-bg
``` 
Dit ziet er naar mijn mening cleaner uit omdat het gemis van } en ; juist goed is. Het nadeel dat ik hiermee heb is de gewenning van het gebruik ervan. 

**.css**
```
body {
  color: seashell;
  background: darkslategrey;
}
```
En natuurlijk normale css. 

### Main features 
De meest 'powerfull' features van sass zijn:
( voor meer uitleg over deze features bekijk [Sass: Sass Basics Guide](https://sass-lang.com/guide) )

- Variables 

- Nesting

- Partials

- Modules

- Mixins

- Extend/Inheritance

- Operators 

### Conclusie 

Sass heeft een hele goede indruk op me achtergelaten dit komt door de makkelijke en duidelijke syntax na lezen van de documentatie heb ik namelijk al het gevoel dat ik dit goed kan gaan gebruiken voor het project. Daarnaast zijn de features die Sass heeft naar mijn mening een goede aanvulling op normale css en is hier genoeg over te vinden in de documentatie. 

## Less
Less is een pre-processor geinspireerd door Sass de twee lijken ook erg op elkaar en werken ook vrij wel hetzelfde. Less is gemaakt met JavaScript inplaats van Ruby. Je kan Less installeren via node.js of via een stylesheet link van de browser. 

Hieronder een syntax voorbeeld. Let op hoe erg dit op Sass (scss) lijkt. 

**Less**
```
@width: 10px;
@height: @width + 10px;

#header {
  width: @width;
  height: @height;
}
```
Hier zie je een variable genaamd @width in samenwerking met een operator +.

**scss**

**css**
```
#header {
  width: 10px;
  height: 20px;
}
```

 



## Resources
[CSS Post-Processors For Beginners: Tips and Resources](https://www.hongkiat.com/blog/css-post-processors-tips-resources/) By Jake Rocheleau in Web Design. Updated on November 1, 2018. <br>
[CSS preprocessor](https://developer.mozilla.org/en-US/docs/Glossary/CSS_preprocessor) MDN web docs <br>
[Popular CSS Preprocessors With Examples: Sass, Less & Stylus](https://raygun.com/blog/css-preprocessors-examples/#:~:text=Currently%2C%20the%20three%20most%20popular,and%20with%20their%20own%20syntaxes.) By Anna Monus | Posted May 2, 2018 <br>
[Sass documentation](https://sass-lang.com/documentation) Sass 



