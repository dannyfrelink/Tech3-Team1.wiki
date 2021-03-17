JavaScript schrijven wij in camelCase en in de Engelse taal. Hiernaast maken wij gebruik van de volgende linter eigenschappen:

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