### POST CheckOntology: http://127.0.0.1:5000/check-ontology/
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
```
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