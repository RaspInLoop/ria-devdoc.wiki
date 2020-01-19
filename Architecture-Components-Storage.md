# Storage
## Status of Development
**Started**
## Overview
Specific services will be accessible to query and store informations
Currently several types of information have to be stored:
* User's profiles, preference, etc...
* model related information (template model, tree package, and instance of model for each users)
* Simulation settings, simulation history and their results
## Specification
Storage services should expose a graphQL endpoint.
Here is the schema for the model storage: [model.graphqls](https://github.com/RaspInLoop/ria-model-storage-service/blob/master/src/main/resources/org.raspinloop.web.riamodelstorageservice/model.graphqls)

More detailed specifications could be found here: [ria-model-storage-service](Implementation-Services-model-storage-service)

**Note:** Static documentation should be generated  from graphqls files 
## Implementation
Currently only the model storage is implemented and can be found here: [ria-model-storage-service](https://github.com/RaspInLoop/ria-model-storage-service)

## Further Idea