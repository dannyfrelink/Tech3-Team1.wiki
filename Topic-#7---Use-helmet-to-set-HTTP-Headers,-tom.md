Helmet is een package die zorgt voor het verbeteren van de veiligheid van een Express app.
De makers zelf zeggen dat het niet dat het een garantie is voor alle beveiliging, omdat het vooral een **hulpmiddel** is. 

Helmet is beschikbaar op de [repository](https://github.com/helmetjs/helmet) en op hun [webpagina](https://helmetjs.github.io/).

Helmet lost kwetsbaarheden op door de HTTP header correct in te stellen.

Een HTTP header is de informatie die wordt meegegeven bij een request van de webpagina. In de header kan informatie staan over de datum, de server, het type bestand dat wordt opgevraagd en de path van het opgevraagde bestand.

Dit is hoe de HTTP header er momenteel uitziet bij het opvragen van de /likes pagina van ons prototype.


```
Request URL: http://localhost:5555/liked
Request Method: POST
Status Code: 200 OK
Remote Address: [::1]:5555
Referrer Policy: strict-origin-when-cross-origin
Connection: keep-alive
Content-Length: 12738
Content-Type: text/html; charset=utf-8
Date: Sun, 28 Mar 2021 10:23:19 GMT
ETag: W/"31c2-2C7i1FZFg0h73OfMIBgrjzTCdx0"
Keep-Alive: timeout=5
X-Powered-By: Express
```
Dit zijn verschillende stukken informatie die bij de request worden vrijgegeven.

Door het stukje `X-Powered-By: Express` kan een hacker zien dat het een Express server is. Dit kan hij gebruiken om je server aan te vallen.


Instellingen in deze header zijn belangrijk voor de veiligheid, en daarvoor kan Helmet worden gebruikt.

Helmet installeer ik met `npm install helmet --save`

Ik moet het ook als required aangeven in de index.js 

```js
const express = helmet("helmet");
app.use(helmet());



```



Ook is Express een vereiste, omdat de beveiliging werkt voor servers die geschreven zijn met Express.

Helmet zorgt er dus onder andere voor dat dit niet meer in de header komt te staan.
