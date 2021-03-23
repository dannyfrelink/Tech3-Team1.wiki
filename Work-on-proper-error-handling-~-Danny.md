## Try statement

Error handling kan worden toegevoegd door gebruik te maken van van een try statement. Bij een try statement moet er altijd gebruik worden gemaakt van in ieder geval een _try blok_ én een _catch blok_ of een _finally blok_. In een try blok moet in ieder geval één statement toegevoegd zijn om uit te voeren. Dit geeft dus drie mogelijke manieren voor de statement:

- _try_ gecombineerd met _catch_
- _try_ gecombineerd met _finally_
- _try_ gecombineerd met _catch_ en _finally_

Een catch blok bestaat uit een statement die aangeeft wat er gedaan moet worden als er een fout is in het try blok. Als er één statement in het try blok (of in de functie in het try blok) een fout heeft, wordt de controle direct overgeplaatst naar het catch blok. Wanneer er geen fout is in het try blok, wordt het catch blok genegeerd.

Het finally blok wordt altijd pas uitgevoerd wanneer de try en catch blokken allebei zijn uitgevoerd. Ongeacht of er een fout in het try blok plaats vindt, wordt het finally blok uitgevoerd.

Hieronder is een voorbeeld te zien van hoe de try statement eruit ziet:

```js
try {
	console.log('Statement die moet worden uitgevoerd');

}
catch (error) {
	console.error('Error melding:', error);
}
finally {
	console.log('Try statement afgelopen')
}
```

## Bron
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch