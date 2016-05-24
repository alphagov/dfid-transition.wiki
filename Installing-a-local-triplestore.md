We've been attempting to make the triples a bit easier to work with. The [Swirrl platform](http://linked-development.org), while very good, is subject to contention, throttling and resource limits. We also can't add any missing triples ourselves.

Instead, we've been experimenting with a local installation of [Apache Jena/Fuseki](https://jena.apache.org/documentation/serving_data/) and loading the triples from the source of the Swirrl triplestore in [this ZIP file](http://r4d.dfid.gov.uk/RDF/R4DOutputsData.zip).

```bash
brew install fuseki
fuseki-server --update --mem /ds
curl http://r4d.dfid.gov.uk/RDF/R4DOutputsData.zip > ~/Downloads/R4DOutputsData.zip
cd ~/Downloads
unzip R4DOutputsData.zip
find R4DOutputsData/ | xargs -I {} s-post http://localhost:3030/ds/data r4d {}
```