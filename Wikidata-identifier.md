The Wikidata identifier harnesses the file format signatures in Wikidata that can be made to be compatible with Siegfried. Data can be downloaded to create a new identifier and that identifier used to scan the objects in your collection. 

For **developers** the exposed aspects of the integration API have been documented and can be viewed on [go.dev](https://pkg.go.dev/github.com/richardlehane/siegfried/pkg/wikidata). As well as the rest of the [Siegfried](https://pkg.go.dev/github.com/richardlehane/siegfried/) interfaces. 

For **users**, then a basic understanding of the Roy tool and [how to build identifiers](https://github.com/richardlehane/siegfried/wiki/Building-a-signature-file-with-ROY) will be helpful. Understanding Siegfried's [identification capabilities](https://github.com/richardlehane/siegfried/wiki/Identifying-file-formats) will also be useful. 

## Overview

Given prior knowledge of Siegfried and how to configure its defaults, the commands below can be used to make use of the Wikidata integration. 

### Harvesting

Harvest a Wikidata signature file as follows: `./roy harvest -wikidata`

The file which this creates can be found at `$HOME/<user>/siegfried/wikidata/wikidata-definitions-<wikidata-version>`.

The SPARQL query used to generate version 1.0.0 of the Wikidata identifier should be in the Wikidata SPARQL module [here](https://github.com/richardlehane/siegfried/blob/master/pkg/config/internal/wikidatasparql/sparql.go).

Version 1.0.0. of the identifier used the following query:

```sparql
# Return all file format records from Wikidata.
#
select distinct ?uri ?uriLabel ?puid ?extension ?mimetype ?encodingLabel ?referenceLabel ?date ?relativityLabel ?offset ?sig
where
{
  ?uri wdt:P31/wdt:P279* wd:Q235557.               # Return records of type File Format.
  optional { ?uri wdt:P2748 ?puid.      }          # PUID is used to map to PRONOM signatures proper.
  optional { ?uri wdt:P1195 ?extension. }
  optional { ?uri wdt:P1163 ?mimetype.  }
  optional { ?uri p:P4152 ?object;                 # Format identification pattern statement.
    optional { ?object pq:P3294 ?encoding.   }     # We don't always have an encoding.
    optional { ?object ps:P4152 ?sig.        }     # We always have a signature.
    optional { ?object pq:P2210 ?relativity. }     # Relativity to beginning or end of file.
    optional { ?object pq:P4153 ?offset.     }     # Offset relatve to the relativity.
    optional { ?object prov:wasDerivedFrom ?provenance;
       optional { ?provenance pr:P248 ?reference;
                              pr:P813 ?date.
                }
    }
  }
  service wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE], <<lang>>". }
}
order by ?uri
```

#### Changing the WikiBase URI

If you have access to another [WikiBase](https://wikiba.se/) implementation that can serve Wikidata compatible file format information you can change the URI from where the information is harvested as follows:

* `./roy harvest -wikidataendpoint http://sparql.example.com`

### Building

Siegfried's binary representation of a signature file is called an Identifier. The identifier must be compiled. It can be compiled using many different combinations discussed in the Roy documentation. We will focus on Wikidata with PRONOM and Wikidata without PRONOM. 

#### PRONOM

Wikidata will be build with PRONOM by default. What this does is look for PRONOM identifiers in the Wikidata dataset. Those identifiers might not have a signature associated with them where PRONOM does. We supercharge Wikidata by making use of a set of both information sources. 

`./Roy build -wikidata`

#### No PRONOM

To build a Wikidata identifier without PRONOM, for example, to test your Wikidata developed signatures more easily:

`./Roy build -wikidata -nopronom`

#### Logging

Roy will output information specific to the Wikidata identifier which can be helpful to you to see the amount of information in Wikidata that you can expect to use. An example below shows that there are 192 records with signatures. This means the Wikidata identifier on its own can identify up to 192 file formats through binary pattern matching. 

```json
{
  "AllSparqlResults": 13187,
  "CondensedSparqlResults": 4582,
  "SparqlRowsWithSigs": 2927,
  "RecordsWithPotentialSignatures": 196,
  "FormatsWithBadHeuristics": 4,
  "RecordsWithSignatures": 192,
  "MultipleSequences": 11,
  "AllLintingMessages": [
    "Use the `-wikidataDebug` flag to build the identifier to see linting messages"
  ],
  "AllLintingMessageCount": 134,
  "RecordCountWithLintingMessages": 116
}
```
Linting can help you in developing file format signatures in Wikidata and identifying errors in that process. It is described below. 

### Inspect

Signatures can be inspected on a case-by-case basis. To lookup a Wikidata identifier to see the signature compiled into the identifier you can do the following

`./roy inspect -wikidata <Wikidata QID>`

E.g. FLAC (Free Lossless Audio Codec)

`./roy inspect -wikidata Q27881556`

### Linting

### Language

## Terminology

* QID: [Identifiers in Wikidata](https://www.wikidata.org/wiki/Q43649390) have a `Q` prefix. `Q`-Identifier.
* Wikibase: A semantic web platform on which Wikidata is built.
* Roy: Tool to harvest and build (compile) Siegfried identifiers from sources such as Wikidata.
* Siegfried: A consumer of the Roy built identifier, returning file-format information based on binary pattern matching. 


