New ontologies can be added to the SDD-Gen by using the upload webpage: `http://localhost:5000/upload/`
![Screenshot 2024-04-11 at 10 24 13 AM](https://github.com/johnsm21/SDD-Gen/assets/43186736/fd730298-f6ec-4812-9c3e-f5060d52210f)

Use the browse button to choose the ontology file on your local computer to upload to the SDD-Gen server and click upload to start the process. SDD-Gen currently supports rdf, xml, owl, ttl, n3, and ntriples file formats. Please note that this one-time process can take some time to complete, depending on the ontology size.


You can check on the status of all ontologies uploaded on the ontologies page: `http://localhost:5000/ontologies/`
![Screenshot 2024-04-11 at 10 24 53 AM](https://github.com/johnsm21/SDD-Gen/assets/43186736/8ea06599-6033-464c-a3c8-62a7c0ef484a)

This page displays the IRIs of each uploaded ontology, their version information, and whether SDD-Gen has finished generating embeddings.