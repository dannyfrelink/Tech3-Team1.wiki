As your application becomes 'larger' it's common to add an extra testing step. Basically unit testing is checking that a function by itself, separate from everything around, should do what it is intended to do. Mocha (a JavaScript test framework) can be a good starting point

## Doel van Testing in Javascript
Je hebt een stuk code en je verwacht een bepaalde uitkomst. Vervolgens test je of je de gewenste uitkomst krijgt door de code te runnen. Als deze succesvol is, dan hoef je natuurlijk niets te veranderen. Wanneer het onsuccesvol is krijg je een foutmelding en moet je de code aanpassen. Dit testsysteem kan gemakkelijker en geautomatiseerd worden. Hierdoor hoef je niet alles handmatig te testen binnen je applicatie. Geautomatiseerde tests kunnen blijven runnen wanneer er aanpassingen plaatsvinden binnen de code om te zien of deze aanpassingen een stuk code beïnvloeden. 

Door te blijven testen kun je sneller errors vinden en bespaar je veel tijd. 

Tests die volledig geïsoleerde stukken code testen (bijv. 1 functie) zijn Unit Tests. Dit is waar ik mij op ga focussen. 

## Tools
Om te kunnen testen zijn er drie verschillende tools:
1. Test runner - Voert de test uit en geeft een samenvatting van de resultaten (Mocha)(Jest)
2. Assertion Library - Helpt met het bepalen van onze verwachtingen (Chai)(Jest)
3. Headless browser - Alleen voor E2E. 
Ik zal zelf alleen de eerste nodig hebben. Ik ga hiervoor Jest gebruiken sinds deze test runner er fijn uitziet voor beginners en minder regels vereist zoals bij Mocha. 

## Getting started
Om te beginnen moet je een testfile maken om bepaalde code te maken. Deze krijgt dezelfde naam als de file die je wilt gaan testen, maar dan met test er tussen. Bijv. index.js -> index.test.js. 

## How it looks
```javascript
const { naam van functie } = require('route');

test('wat test moet doen', () => {
   const naam = functienaam(parameter1, parameter2);
   expect(naam).toBe(output);
});
```
Om dit te runnen verander je het testscript binnen de package.json naar `"test": "jest"`. Vervolgens run je npm test in de terminal. Nu krijg je te zien of de test 'passed' is. 

## Resources
[Introduction to testing - Jest](https://www.youtube.com/watch?v=r9HdJ8P6GQI&t=976s)
[Mocha](https://www.youtube.com/watch?v=k4GFqgBR2qc)