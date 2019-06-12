## POST Check Ontology: http://127.0.0.1:5000/check-ontology/
#### Description:
Takes in a set of ontology IRIs and returns a set of boolean corresponding to if an ontology is installed and ready to be used for SDD generation. 
#### Headers: Content-Type application/json
#### Body raw (application/json)
```json
{
    "source-urls": [
            "http://xmlns.com/foaf/0.1/",
            "http://hadatac.org/ont/chear"
    ]
}
```
#### Response
```json
{
    "source-urls": [
        {
            "ready": false,
            "url": "http://xmlns.com/foaf/0.1/"
        },
        {
            "ready": true,
            "url": "http://hadatac.org/ont/chear"
        }
    ]
}
```


## POST Load Ontology: http://127.0.0.1:5000/load-ontology
#### Description:
Takes in a set of ontology IRIs and loads them into the SDD mapper. 
#### Headers: Content-Type application/json
#### Body raw (application/json)
```json
{
    "source-urls": [
            "http://hadatac.org/ont/chear"
    ]
}
```
#### Response
```json
{
    "source-urls": [
        {
            "ready": true,
            "url": "http://hadatac.org/ont/chear"
        }
    ]
}
```


### POST Populate SDD: http://127.0.0.1:5000/populate-sdd/
#### Description:
Takes in a set of ontology IRIs, N the number of responses for each ontological term, a data dictionary and generates an SDD with the top N matches ontological term for each attribute.
#### Headers: Content-Type application/json
#### Body raw (application/json)
```json
{
    "source-urls": [
            "http://hadatac.org/ont/chear"
    ],
    
    "N": 3,
    
    "data-dictionary": [
        {
            "column": "id",
    	    "label":  "Identification",
            "description": "User's ID number"
        }
    ]
}
```
#### Response
```json
{
    "sdd": {
        "Dictionary Mapping": {
            "columns": [
                {
                    "attribute": [
                        {
                            "confidence": 0.9,
                            "value": "hasco:originalID"
                        },
                        {
                            "confidence": 0.7,
                            "value": "sio:Number"
                        },
                        {
                            "confidence": 0.25,
                            "value": "chear:Weight"
                        }
                    ],
                    "attributeOf": [
                        {
                            "confidence": 0.85,
                            "value": "??mother"
                        },
                        {
                            "confidence": 0.85,
                            "value": "??child"
                        },
                        {
                            "confidence": 0.5,
                            "value": "??birth"
                        }
                    ],
                    "column": "id"
                }
            ],
            "virtual-columns": [
                {
                    "column": "??prepregnancy",
                    "entity": [
                        {
                            "confidence": 0.8,
                            "value": "chear:PrePregnancy"
                        },
                        {
                            "confidence": 0.7,
                            "value": "chear:Pregnancy"
                        },
                        {
                            "confidence": 0.6,
                            "value": "chear:Birth"
                        }
                    ]
                }
            ]
        }
    }
}
```