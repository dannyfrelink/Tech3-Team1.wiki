As your application becomes 'larger' it's common to add an extra testing step. Basically unit testing is checking that a function by itself, separate from everything around, should do what it is intended to do. Mocha (a JavaScript test framework) can be a good starting point

## Doel van Testing in Javascript
Je hebt een stuk code en je verwacht een bepaalde uitkomst. Vervolgens test je of je de gewenste uitkomst krijgt door de code te runnen. Als deze succesvol is, dan hoef je natuurlijk niets te veranderen. Wanneer het onsuccesvol is krijg je een foutmelding en moet je de code aanpassen. Dit testsysteem kan gemakkelijker en geautomatiseerd worden. Hierdoor hoef je niet alles handmatig te testen binnen je applicatie. Geautomatiseerde tests kunnen blijven runnen wanneer er aanpassingen plaatsvinden binnen de code om te zien of deze aanpassingen een stuk code beïnvloeden. 

Door te blijven testen kun je sneller errors vinden en bespaar je veel tijd. 

Tests die volledig geïsoleerde stukken code testen (bijv. 1 functie) zijn Unit Tests. Dit is waar ik mij op ga focussen. 

## Tools
Om te kunnen testen heb ik drie tools nodig
1. Test runner - Voert de test uit en geeft een samenvatting van de resultaten (Mocha)(Jest)
2. Assertion Library - Helpt met het bepalen van onze verwachtingen (Chai)(Jest)
3. Headless browser - Alleen voor E2E. 

## Getting started
Om te beginnen moet je een testfile maken om bepaalde code te maken. Deze krijgt dezelfde naam als de file die je wilt gaan testen, maar dan met test er tussen. Bijv. index.js -> index.test.js. 


## Resources
[Introduction to testing](https://github.com/dannyfrelink/Tech3-Team1/wiki/Implement-Unit-Testing/_edit)