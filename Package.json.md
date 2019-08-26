## Structure

```json
{
  "name": "Name of the package.",
  "version": "Version of the package.",
  "description": "Description of the package",
  "main": "Entry point of the application",
  "scripts":{ 
      "name of script" : "script"
  },
  "author": "Name of Author.",
  "license": "License of the package.",
  "dependencies": {  
    "name of dependency ": "Version of dependency."
  },
  "devDependencies": {
    "name of dependency": "Version of dependency."
  }
```

## Example
````json
{
  "name": "Typescript",
  "version": "1.0.0",
  "description": "My Typescript project",
  "main": "Main.js",
  "scripts":{
    "compile": "tsc Main.ts",
    "run": "node Main.js",
    "compileAndRun": "npm run compile && npm run run"
  },
  "author": "Sebastian Körner",
  "license": "ISC",
  "dependencies": {
    "@types/express": "^4.17.1",
    "@types/node": "^12.7.2",
    "express": "^4.17.1"
  },
  "devDependencies": {
    "routing-controllers": "^0.7.7"
  }
}
````
