~ Danny Frelink

## Code standards

- Javascript schrijven wij in camelCase en in de Engelse taal;
- We maken gebruik van _const_ en _let_ (geen var);
- We gebruiken indents van 1 default tab (grootte van 4 spaties);
- We sluiten iedere regel af met een punt-komma;
- Functies hebben hun openingshaakjes {} op dezelfde regel;
- We maken gebruik van enkele quotes;
- We gebruiken EJS als onze Template Engine.

Om ervoor te zorgen dat bovenstaande code standaarden allemaal nageleefd worden, maken wij gebruik van het volgende linter bestand:

```json
{
	"env": {
		 "node": true,
		 "commonjs": true,
		 "es2021": true
	},
	"extends": "eslint:recommended",
	"parserOptions": {
		 "ecmaVersion": 12
	},
	"rules": {
		 "indent": [
			  "error",
			  "tab"
		 ],
		 "linebreak-style": [
			  "error",
			  "unix"
		 ],
		 "quotes": [
			  "error",
			  "single"
		 ],
		 "semi": [
			  "error",
			  "always"
		 ]
	}
}
```