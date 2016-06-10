Basic form object syntax
----------------------
```json
{"form":{
  "meta":{
    "name": "This contains meta data stuff",
    "run_when_state_change": "Path to rule / change engine that has to be run"
  },
  "fields":[
    {
      "name": "Name of the field",
      "type": "What field type it is",
      "value": "The value object the field contains",
      "meta":{
        "error": "Error message if any",
        "active": "Meta can contain any stuff. Am using to store errors and
        active status"
      }
    }
  ]
}}
```
How it works
--------------

The basic form object is as shown above. In it the key ```"run_when_state_change"``` says what code must be rum when the form state changes or before the form gets submitted. To this code the form object is passed, which further modifies the form.

For example the below form

```json
{"form":{
  "meta":{
    "name": "Sign in",
    "run_when_state_change": "check_sign_in"
  },
  "fields":[

    {
      "name": "username",
      "type": "String",
      "value": "Gandhi",
      "meta":{
        "error": ""
      }
    },

    {
      "name": "password",
      "type": "string",
      "value": "",
      "meta":{
        "error": ""
      }
    },
  ]
}}
```

When validated will run check_sign_in , and will pass itself to it and will change to following, where error in password field is filled

```json
{"form":{
  "meta":{
    "name": "Sign in",
    "run_when_state_change": "check_sign_in"
  },
  "fields":[

    {
      "name": "username",
      "type": "String",
      "value": "Gandhi",
      "meta":{
        "error": ""
      }
    },

    {
      "name": "password",
      "type": "string",
      "value": "",
      "meta":{
        "error": "cannot be blank"
      }
    },
  ]
}}
```