Below is the current format for migratory.json:

```json
{
      "Destination Label":
      {
         "host": "",
         "database": "",
         "type": "",
         "schema": ""
      }, 
}
```


This will soon be upgraded to the following format:

```json
{
   "environments":
   {
      "Destination Label":
      {
         "host": "",
         "database": "",
         "type": "",
         "schema": ""
      }
   },
   "migrationDirectory": "migrations",
   "migrationManifest": "migratoryManifest.json"
}

```
