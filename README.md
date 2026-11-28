# Ontología EDINT del Censo de Establecimientos Comerciales

[![Documentación](https://img.shields.io/badge/documentaci%C3%B3n-edint.es-blue)](https://edint.es/def/censo-locales)
![Prefijo](https://img.shields.io/badge/prefijo-edintcom-informational)
[![Licencia](https://img.shields.io/badge/licencia-CC%20BY--SA%204.0-lightgrey)](LICENSE)

La ontología de Establecimiento Comercial representa los datos de los espacios comerciales, sus agrupaciones y sus licencias.

## Propósito y alcance de la ontología (Purpose and scope of the ontology)

El propósito de esta ontología es proporcionar un vocabulario común para la representación de las entidades y los datos principales relacionados con los establecimientos comerciales de un municipio, sus agrupaciones y sus licencias. También incluye las agrupaciones comerciales, como mercados y centros comerciales, y las terrazas asociadas a los establecimientos.

## Prefijo y espacio de nombres (Prefix and namespace)

El prefijo de esta ontología es `edintcom` y se publica bajo el espacio de nombres https://edint.es/def/censo-locales#

## Modelo conceptual (Ontology conceptualization)

![Diagrama del modelo conceptual](diagrams/diagrama.png)

## Estructura del repositorio (Repository structure)

El repositorio debe contener (al menos) las siguientes carpetas

| Carpeta | Descripción |
|--------|--------------|
| **diagrams/** | Contiene diagramas y otros recursos que representan el modelo conceptual de la ontología (por ejemplo, jerarquías de clases, relaciones). |
| **documentation/** | Contiene la documentación de la ontología y artefactos relacionados en formato HTML o dirigida a usuarios. |
| **tests/** | Contiene las pruebas para la evaluación de la ontología. |
| **kos/** | Contiene la implementación de vocabularios controlados o KOS, generalmente implementaciones SKOS en RDF.|
| **ontology/** | Contiene los archivos de implementación de la ontología en formatos como .owl, .rdf, .ttl o .jsonld |
| **requirements/** | Contiene todos los documentos utilizados para definir los requisitos de la ontología: ejemplos de datos, preguntas de competencia, requisitos funcionales, casos de uso, etc. |
| **shapes/** | Contiene las restricciones SHACL utilizadas para validar datos respecto a la ontología.  |

## Relación con ontologías anteriores (Relationship with previous ontologies)

Esta ontología sustituye a la ontología `http://vocab.ciudadesabiertas.es/def/comercio/tejido-comercial`, desarrollada en el proyecto Ciudades Abiertas (repositorio [CiudadesAbiertas/vocab-comercio-censo-locales](https://github.com/CiudadesAbiertas/vocab-comercio-censo-locales)). La ontología anterior está deprecada: sus ficheros la marcan con `owl:deprecated` e indican, término a término, el término de esta ontología que lo sustituye (`dcterms:isReplacedBy`) o el más próximo (`rdfs:seeAlso`). Su URI se mantiene por compatibilidad, pero los datos nuevos deben usar esta ontología.

Las correspondencias entre ambas ontologías están en [`alignments/ontologia-anterior.ttl`](alignments/ontologia-anterior.ttl) (`skos:exactMatch` para equivalencias exactas y `skos:closeMatch` para aproximadas).

La ontología anterior se publicaba con la URI de tejido comercial (`http://vocab.ciudadesabiertas.es/def/comercio/tejido-comercial`).

*This ontology supersedes the deprecated ontology `http://vocab.ciudadesabiertas.es/def/comercio/tejido-comercial`; the old one keeps its IRIs for backwards compatibility.*

## Mantenimiento y evolución (Maintenance and evolution)

Para manejar las incidencias o mejoras sugeridas con respecto a la ontología, recomendamos seguir las guías proporcionadas en ([Issues Management](./ISSUES.md)) para generar una incidencia.

## Financiación (Funding)

Esta ontología ha sido desarrollada en el contexto del Espacio de Datos para las Infraestructuras Urbanas Inteligentes ([EDINT](https://edint.es)).

![Logos](./resources/EDINT_UE_V-Color.png)
