This is the "official" (if you want to call it that) JSON-Form specification:

```javascript
{
  "key": "someKey", // The key to place the value of the result of the field
  "type": "fieldType", // The type of field it is
  "required": false,
  "label": "Field Label",
  "description": "Field Description",
  "disabled": false,
  "placeholder": "Enter text here",
  "options": [], // array of options for radio buttons/checkboxes/selects/etc.
  "data": { // various properties reserved for JSON-Form implementations and templates
    
  },
  "meta": {} // various other properties reserved for developers using a JSON-Form implementation
}
```

// in development