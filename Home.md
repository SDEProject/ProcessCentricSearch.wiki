# Process Centric Search API

**GET** /process_search/searches/

GET parameters:
```json
{
  "intentName": "search",
  "comune": "",
  "class_to": "",
  "checkin": "",
  "subject": "",
  "region": "",
  "poi_activity_from": "",
  "poi_activity_to": "",
  "path_number": "",
  "information": "",
  "shop_enum": "",
  "order": "",
  "path_difficulty": "",
  "info_equipment": "",
  "durata": ""
}
```

Response: 200
```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": [""]
     }
  }] 
}
```

Response: 400
```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": [""]
     }
  }] 
}
```

Response: 404
```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": [""]
     }
  }] 
}
```

Response: 500
```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": [""]
     }
  }] 
}
```

