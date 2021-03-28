~ Tristan Varewijck

# Topic
**Pre-processors and Post Processors with css** <br>
_You can use node.js to build an 'asset pipeline'. Have a look at some preprocessors like sass, postcss or anything similar and implement those into the team project._

# Table of contents
- [Pre-processors](#Pre-processors)
- [Sass](#Sass)
  - [Main Features Sass](#Main-features-Sass)
- [Less](#Less)
  - [Main Features Less](#Main-features-Less)
  - [Input and Output](#Input-and-after-Output)
  - [The big difference](#The-big-difference)
- [Conclusie](#Conclusie)
- [Post-processors](#Post-processors)
   - [Before and after post-processing](#Before-and-after-post-processing)
- [Resources](#Resources)

***

# Pre-processors 
Een pre-processor is een programma waarmee je op een efficiënte manier css kan schrijven. Het kan voorkomen dat je veel de zelfde code typt in een project waardoor het voelt alsof je veel herhaaldelijke code schrijft. (wat vaak dus ook zo is) Zo een pre-processor heeft een eigen syntax die wordt 'gecompiled' tot normale css zodat browsers dit ook kunnen lezen. Veel pre-processors komen met extra functies die je eigenlijk alleen in programmeer talen ziet, zoals: variables, loops, functions en mixins binnen css, waardoor het voelt alsof je met een programmeer taal bezig bent. 

Om te bepalen welke pre-processor het beste is heb ik de 2 populairste onderzocht en dat zijn: Sass en Less. 

# Sass
Sass is de oudste pre-processor die er is en zorgt ervoor dat front-end developers onder andere if/else statements, for/while/each loops en inheritance kunnen gebruiken in hun css zodat ze nog complexere styling kunnen maken. 
Binnen Sass heb je de keuze in 2 verschillende extensies namelijk: .sass en .scss. De .sass extensie gebruikt de oudere syntax van sass maar is ook de meest gebruikte. Daarnaast heb je .scss die een nieuwere syntax gebruikt maar die niet heel veel afwijkt. Dus de keuze ligt echt bij jezelf een feitje over Sass is dat het gebouwd is met Ruby. 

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
Er word gebruik van gemaakt van variables, wat een functie is van sass. Hiermee kan je bijvoorbeeld veel voorkomende kleuren opslaan zodat je niet telkens de hex codes op hoef te schrijven. 

**.sass** 
``` 
$primary-color: blue
$primary-bg: yellow

body
  color: $primary-color
  background: $primary-bg
``` 
Dit ziet er naar mijn mening cleaner uit door het gemis van } en ;. Het nadeel dat ik hiermee heb is de gewenning van het gebruik ervan. 

**.css**
```
body {
  color: seashell;
  background: darkslategrey;
}
```
En natuurlijk normale css. 

## Main features Sass 
De meest 'powerfull' features van sass zijn:
( voor meer uitleg over deze features bekijk [Sass: Sass Basics Guide](https://sass-lang.com/guide) )

- Variables 

Je kan variabele een standaard waarde geven die je later kan gebruiken in je code zodat je niet telkens herhaaldelijke syntax hoeft te schrijven.
```
$font-stack:    Helvetica, sans-serif;
$primary-color: #333;

body {
  font: 100% $font-stack;
  color: $primary-color;
}
```
- Nesting

Met nesting kan je HTML elementen die in elkaar zitten apart stylen.  
```
nav {
  width: 100%; 
      ul {
        margin: 0;
        padding: 0;
        list-style: none;
  }
```
- Partials

Met Sass kan je css opsplitsen in kleine stukjes en die 'includen' op plekken waar je ze hebt dit werkt vergelijkend op de manier dat je met een template engine zoals pug of ejs een stukje HTML kan schrijven en die in de index.html kan inladen. Omdat dit HTML is dat vaker terugkomt. De styling voor de footer zal bijvoorbeeld in een aparte file kunnen genaamd: `_footer.scss`

- Mixins

Met Mixins kan je code die bijvoorbeeld een webkit nodig hebben om het goed te doen op meerdere browsers aan een @mixin koppelen in dit geval heet de Mixin transform met de parameter $property. Op de .box word deze mixin toegevoegd met @include en wordt de parameter vervangen door de property rotate.
```
@mixin transform($property) {
  -webkit-transform: $property;
  -ms-transform: $property;
  transform: $property;
}
.box { @include transform(rotate(30deg)); }
```
- Operators

De operators kan je op vele manieren gebruiken in dit geval is het gebruikt om de width te bereken. Maar je zou bijvoorbeeld ook kleur waardes kunnen berekenen.
```
article[role="main"] {
  float: left;
  width: 600px / 960px * 100%;
}
```

# Less
Less is een pre-processor geïnspireerd door Sass de twee lijken ook erg op elkaar en werken ook vrij wel hetzelfde. Less is gemaakt met JavaScript inplaats van Ruby. Je kan Less installeren via node.js of via een stylesheet link van de browser. 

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
```
$primary-color: blue;
$primary-bg: yellow;

body {
  color: $primary-color;
  background: $primary-bg;
}
```

**css**
```
#header {
  width: 10px;
  height: 20px;
}
```

## Main features Less
Omdat Sass erg lijkt op Less maakt het niet erg uit wat je kiest. Alle features die Sass heeft, heeft Less namelijk ook. <br> 
Deze features staan beschreven op: [Less documentation](http://lesscss.org/)

- Variables
 
Net zoals bij Sass kan je variables maken die je later weer kan gebruiken.
```
@width: 10px;
@height: @width + 10px;

#header {
  width: @width;
  height: @height;
}
```
- Mixins

Bij Less werkt een mixin veel simpeler je kan namelijk een class maken wat dan dus een mixin is en die gewoon includen door de class naam met () te schrijven op de plek waar je deze wilt gebruiken. 
```
.bordered {
  border-top: dotted 1px black;
  border-bottom: solid 2px black;
}

#menu a {
  color: #111;
  .bordered();
}

``` 
- Nesting

Nesting werkt net als bij Sass hetzelfde.
```
#header {
  color: black;
  .navigation {
    font-size: 12px;
  }
``` 
- Operators 

Ook met Less kan je operators gebruiken om kleuren, nummer en variabelen te manipuleren. 
```
// numbers are converted into the same units
@conversion-1: 5cm + 10mm; // result is 6cm
@conversion-2: 2 - 3cm - 5mm; // result is -1.5cm
```
- Scope

Net zo als bij Javascript heb je de opties voor global en local scope dit is goed te zien in het volgende voorbeeld: 
```
@var: red;

#page {
  @var: white;
  #header {
    color: @var; // white
  }
}
```
- importing/partials

Ook met Less kan je stukken css schrijven die je op ieder moment in een ander of het zelfde file kan inladen dit kan doormiddel door: 
```
@import "library"; // library.less
@import "typo.css";
```

## The big difference 
_The real differences are found instead in the logical functions: LESS gives users the opportunity to only activate mixins when specific situations occur. This is a helpful feature, but it represents the extent of logical links in LESS. SASS, on the other hand, offers loops and case distinctions as known from programming languages._ (Digital Guid ionos)

## Input and after Output
Omdat Less niet wordt gelezen door browsers zet hij dit om in normale css. De code hieronder komt uit ons project.

**Input** 

```
.filters-hidden{
        .positionBottom();
        background-color: @white-space;
        top: 0;
        width: @width;
        color: @text-color;
        transform: translateY(-100%);
        transition: 1s;
        overflow: hidden;
        nav{
            ul{
                margin-top: 2em;
                margin-bottom: 2.5em;
                .flex-box-alignItemsCenter();
                justify-content: space-evenly;
                
                li{
                    button{
                        border: none;
                        border-radius: 3px;
                        padding: .5em;
                        background-color:@secondary-color;
                        color:@primary-color;
                    }
                }
            }
        }
    }

```
**Output**
```
.explore .filters-hidden {
  position: absolute;
  bottom: 0;
  background-color: #ffffff;
  top: 0;
  width: 100%;
  color: #000000;
  transform: translateY(-100%);
  transition: 1s;
  overflow: hidden;
}
.explore .filters-hidden nav ul {
  margin-top: 2em;
  margin-bottom: 2.5em;
  display: flex;
  align-items: center;
  justify-content: space-evenly;
}
.explore .filters-hidden nav ul li button {
  border: none;
  border-radius: 3px;
  padding: 0.5em;
  background-color: #D3DEFF;
  color: #5A7DEC;
}
```

# Conclusie
Ik vind de Less documentatie duidelijker en uitgebreider maar dat neemt niks weg van Sass. Sass is namelijk populairder waardoor er iets meer over te vinden is. Voor het project maakt het niet veel uit wat ik gebruik terwijl de keuze wel meer bij Less ligt, omdat Sass al door iedereen wordt gebruikt lijkt het me leuk om dan juist Less te gebruiken. Als aanvulling vind ik de syntax van Less iets meer 'down to earth' 
Zoals het gebruik van Mixins lijkt bij Less echt super makkelijk doordat je dus gewoon een class kan maken die je later gewoon kan toevoegen waar je zelf wilt. 

# Post Processors
Nadat je, je css heb geschreven kan je ervoor kiezen om het te pre-processen doormiddel van Sass of Less. Wanneer je dat hebt gedaan heb je de optie om je code door een post-processor te halen die er voor zorgt dat je code volledig up to date is met de beste browser support dit doet hij onder andere door het toevoegen van webkits en kortere code die sneller en beter gelezen wordt door browsers. Het past je code niet aan maar het verbeterd het juist.

Ik heb besloten om de visual studio code extensie 'Autoprefixer' te gebruiken voor het post-processen van de .less css.

## Before and after post processing
Hieronder zie je de less voordat de autoprefixer is gebruikt en nadat autoprefixer is gebruikt. De code die te zien is komt uit het team project van 'block tech'.

**Before:** 
```
header{
    background-color: @primary-color; 
    width: @width; 
    height: 10vh;
    left: 0; 
    top: 0; 
    clip-path: polygon(0 0, 100% 100%, 100% 0);
}
```

**After:** 
```
header{
    background-color: @primary-color; 
    width: @width; 
    height: 10vh;
    left: 0; 
    top: 0; 
    -webkit-clip-path: polygon(0 0, 100% 100%, 100% 0); 
            clip-path: polygon(0 0, 100% 100%, 100% 0);
}
```
Zo als je ziet heeft de autoprefixer een webkit toegevoegd aan de 'clip-path' property dit heeft waarschijnlijk te maken met het gebruik over verschillende browsers.  

 
## Resources
[CSS Post-Processors For Beginners: Tips and Resources](https://www.hongkiat.com/blog/css-post-processors-tips-resources/) By Jake Rocheleau in Web Design. Updated on November 1, 2018. <br>
[CSS preprocessor](https://developer.mozilla.org/en-US/docs/Glossary/CSS_preprocessor) MDN web docs <br>
[Popular CSS Preprocessors With Examples: Sass, Less & Stylus](https://raygun.com/blog/css-preprocessors-examples/#:~:text=Currently%2C%20the%20three%20most%20popular,and%20with%20their%20own%20syntaxes.) By Anna Monus | Posted May 2, 2018 <br>
[Sass documentation](https://sass-lang.com/documentation) Sass <br> 
[Less documentation](http://lesscss.org/#overview) Less <br>
[SASS vs. LESS – a comparison of the two preprocessors](https://www.ionos.com/digitalguide/websites/web-development/sass/#:~:text=Both%20preprocessors%20share%20some%20of,Ruby%2C%20while%20LESS%20uses%20JavaScript.&text=SASS%2C%20on%20the%20other%20hand,as%20known%20from%20programming%20languages.) Digital Guide ionos <br>
[Process CSS with ease](http://pleeease.io/) Pleeease <br>
[CSS Post-Processors For Beginners: Tips and Resources](https://www.hongkiat.com/blog/css-post-processors-tips-resources/#:~:text=Post%2Dprocessing%20happens%20after%20you,prefixes%20for%20certain%20CSS%20properties.)



