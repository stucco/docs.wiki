# Relation Extraction
Relation extraction is the process of identifying relationships between cyber security entities within unstructured text. The entities extracted from the text are transformed into vertices, and the identified relationships become the edges in a new subgraph.

## Approaches
1. Sentence proximity determines relationships
2. Use a relationship dictionary to identify relationship patterns within unstructured text
3. TBD

## Current Implementation
The current relation extraction method utilizes sentence proximity to identify relationships (Approach #1). For this approach, we make the following assumptions:

* A domain label matches a vertex type and a property of that vertex type from the ontology
* Entities within the same sentence may be properties of the same entity
* Entities within 2 sentences of each other have a relationship

### Transforming Labeled Entities into Vertices
For each word, or phrase, labeled with a domain label:

* Use the domain label to find the vertex type in the ontology
* Search this sentence's set of previously created vertices, starting with the most recent
	* If a vertex is found with the same type and it does not have the property specified by the current domain label, then update this vertex's properties with the current word/phrase
	* Otherwise, create a new vertex of the corresponding type and with the appropriate property, then add it to the end of the set of vertices created for this sentence

### Transforming Relationships into Edges
For each pair of vertices created within 2 sentences of each other:

* Use the vertex types to search the ontology for an possible edge between them
* If such an edge is defined in the ontology, then create an edge instance between the pair of vertices in the subgraph

### Benefits
* Creation of the subgraph is dictated by the ontology
	
### Issues
* No distinction between lists of discrete entities and same entity mentioned multiple times, within the same sentence
* Software entities with multiple versions should be split into vertices with only 1 version each

## Development Tasks
[x] Implement a version of relation extraction that uses sentence proximity to determine relationships

[ ] Use regular expressions to distinguish between a list of discrete entities and the same entity mentioned multiple times within the same sentence
	
[ ] Manual create a relationship-pattern dictionary

[ ] Utilize the relationship-pattern dictionary to inform relation extraction, instead of sentence proximity

[ ] Implement an algorithm for splitting software vertices with multiple versions into separate vertices with only one version each