**AUTENTIMINE API VÕTMEGA**

API kasutamiseks tuleb luua organisatisooni alla API kasutaja. Kõigi pöördumiste päised peavad sisaldama API võtit.

```
wget
  --header "Authorization: Bearer <API key>"
  https://api.veera.eu/ext/<endpoint>
```


**AUTENTIMINE TAVAKASUTAJAGA (AEGUB)**

_Allkirjeldatud API ligipääs tavakasutaja kontoga kehtib kuni 01.06.2026. Sealt edasi ainult API võtmega._

Kõigi pöördumiste päised peavad sisaldama ametikoha id-d ja autentimisinfot (_basic auth_). Ametikoha id on vajalik, kuna kasutajale võib olla mitu erinevate õigustega ametikohta.
```
wget
  --header "X-Occupation-Id: <ametikoha id>"
  --header "Authorization: Basic <auth>"
  https://api.veera.eu/ext/<endpoint>
```

Olgu kasutaja api@example.com parooliga `1234PikkParool5678` ja ametikoha id 123. Päring oleks umbes selline
```
wget
  --header "X-Occupation-Id: 123"
  --header "Authorization: Basic YXBpQGV4YW1wbGUuY29tOjEyMzRQaWtrUGFyb29sNTY3OA=="
  https://api.veera.eu/ext/documents
```

**TEENUSPUNKTID (_endpoints_)**

**Organisatsiooni dokumendid**
```
GET https://api.veera.eu/ext/documents

vastuse näidis:
[
  {
    "documentId":1,
    "documentStatus":"open",
    "name":"Dokumendi nimetus",
    "startingYear":2023,
    "startingMonth":1,
    "periodLength":12,
    "masterClassifierField":"konto",
    "sumField":"summa"
  },
  ...
]
```

**Dokumendi eelarved**
```
GET https://api.veera.eu/ext/document/<dokumendi id>/budgets

vastuse näidis:
[
  {
    "organizationId":1,
    "documentId":69,
    "documentStatus":"open",
    "budgetId":420,
    "budgettStatus":"open",
    "name":"Eelarve 2023",
    "type":"COMMON",
    "tags":["0123", "projekt"]
  },
  ...
  {
    "organizationId":1,
    "documentId":69,
    "documentStatus":"open",
    "budgetId":430,
    "budgetStatus":"open",
    "name":"I lisaeelarve",
    "type":"COMMON",
    "tags":["987"]
  }
]
```

**Klassifikaatorite loetelu**
```
GET https://api.veera.eu/ext/document/<dokumendi id>/classifiers

vastuse näidis:
[
  {
    "documentId":1,
    "name":"Kontoplaan",
    "fieldName":"konto",
    "itemName":"Konto",
    "itemCanChangeSign":false,
    "description":null,
    "required":true,
    "groupedBy":["kasumiaruanne","tuludkulud"],
    "code":{
      "minLength":1,
      "maxLength":10,
      "hierarchical":false,
      "typeName":"Number",
      "typeRegex":"^[0-9]+$"
    }
  },
  ...
  {
   "documentId":1,
    "name":"Osakonnad",
    "fieldName":"osakond",
    "itemName":"Osakond",
    "itemCanChangeSign":false,
    "description":null,
    "required":true,
    "groupedBy":[],
    "code":
    {
      "minLength":1,
      "maxLength":10,
      "hierarchical":false,
      "typeName":"Code",
      "typeRegex":"^([a-zA-Z0-9_\\-\\.\\/]+)$"
    }
  }
]
```

**Klassifikaatori kirjed**
```
GET https://api.veera.eu/ext/document/<dokumendi id>/classifier/<fieldName>/items

vastuse näidis:
{
  "list": [
    {
      "classifierFieldName":"osakond",
      "code":"00123",
      "name":"Esimene osakond",
      "description":"undefined",
      "sign":1,
      "unselectable":false,
      "groupedBy":[]
    },
    ...
    {
      "classifierFieldName":"osakond",
      "code":"00321",
      "name":"Teine osakond",
      "description":"undefined",
      "sign":1,
      "unselectable":true,
      "groupedBy":[]
    },
  ]
}
```

**Eelarve (redaktsiooni) info**
```
GET https://api.veera.eu/ext/budget/<eelarve id>

vastuse näidis:
{
  "organizationId":1,
  "documentId":69,
  "documentStatus":"open",
  "budgetId":420,
  "budgetStatus":"open",
  "name":"Eelarve 2023",
  "type":"COMMON",
  "tags":["0123", "projekt"]
}
```

**Eelarve (redaktsiooni) kirjed (AEGUB)**

See teenuspunkt aegub, kasutama peaks allpool kirjeldatud v2 teenuspunkti.
```
GET https://api.veera.eu/ext/budget/<eelarve id>/records

vastuse näidis:
{
  "organizationId":1,
  "documentId":69,
  "documentStatus":"open",
  "startingYear":2023,
  "startingMonth":1,
  "periodLength":12,
  "budgetId":420,
  "budgetStatus":"open",
  "name":"Eelarve 2023",
  "type":"COMMON",
  "tags":["0123", "projekt"],

  "list": [
    {
      "id":"12345",
      "name":"Töötasu",
      "amount":"1250",
      "classifiers":
        {
          "konto":"500000",
          "osakond":"HALDUS",
          "tegevusala":"6100"
        },
      "periods":[],
      "extra":{}
    },
    ...
    {
      "id":"12346",
      "name":"Inventar, tööriistad ja sisseseade",
      "amount":"1250",
      "classifiers":
        {
          "konto":"551001",
          "osakond":"HALDUS",
          "tegevusala":"6100"
        },
      "periods": [
        {
          "year": 2023,
          "month": 1,
          "amount": 250,
        },
        {
          "year": 2023,
          "month": 4,
          "amount": 250,
        },
        {
          "year": 2023,
          "month": 9,
          "amount": 250,
        },
        {
          "year": 2023,
          "month": 12,
          "amount": 500,
        }
      ],
      "extra":{}
    },
  ]
}
```

# API versioon 2

**Eelarve (redaktsiooni) kirjed**

Muudatused:
- `classifiers` objekt on normaliseeritud
- grupeerivad klassifikaatorid tulevad kirjetega kaasa
- valitud klassifikaatoritele antakse lisaks koodile ka nimetus
```
GET https://api.veera.eu/ext/v2/budget/<eelarve id>/records[?titles=<loetelu>]

titles: komadega eraldatud grupeerivate klassifikatorite (andmeväljade) nimetused,
mida soovitakse vastuses lisaks koodile näha.

vastuse näidis:
{
  "organizationId":1,
  "documentId":69,
  "documentStatus":"open",
  "startingYear":2023,
  "startingMonth":1,
  "periodLength":12,
  "budgetId":420,
  "budgetStatus":"open",
  "name":"Eelarve 2023",
  "type":"COMMON",
  "tags":["0123", "projekt"],
  "list": [
    {
      "id":"12345",
      "name":"Töötasu",
      "amount":"1250",
      "classifiers": [
        {
          "code": "KA",
          "title": "Põhitegevus",
          "classifier": "kulugr1"
        },
        {
          "code": "KAT",
          "classifier": "kulugr2"
        },
        ...
        {
          "code": "29020001",
          "title": "Haridus, tegevuskulude toetus",
          "classifier": "projekt"
        },
        {
          "code": "352010",
          "title": "Toetusfond üldhariduskoolide pidamiseks",
          "classifier": "KuluartT"
        },
        {
          "code": "09",
          "classifier": "tegevus1"
        },
        ...
      ],
      "periods":[],
      "extra":{}
    },
    ...
  ]
}
```