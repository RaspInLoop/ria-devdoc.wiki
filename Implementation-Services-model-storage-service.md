   # ria-model-storage-service
code: [ria-model-storage-service](https://github.com/RaspInLoop/ria-model-storage-service)

This service allow addition/update and query model related information:
* Component: Component are block to use for building our model. It is a static object, with fixed default parameters.
* Package: This is the "parent nodes" in the tree of available components.
* Instance: When a component is used in a model it is instantiated, and may have it own name, its own parameters, etc... 

This is a Java SpringBoot 2 project.
It is connected to a mysql server.
It generate it own schema.

[model.graphqls](https://github.com/RaspInLoop/ria-model-storage-service/blob/master/src/main/resources/org.raspinloop.web.riamodelstorageservice/model.graphqls) describe the endpoint which is exposed on `http://127.0.0.1:8080/graphql/`

As a springBoot2 project in running in could, a "spring cloud config" server is used to provide configuration to this project when it start.
For privacy concern, the full provided config is stored in a private repo. the configuration of this project is this one:

    graphql.servlet.mapping = /graphql
    graphql.servlet.enabled = true
    graphql.servlet.corsEnabled = true
    graphql.servlet.exception-handlers-enabled = true
    graphql.servlet.contextSetting = PER_REQUEST_WITH_INSTRUMENTATION
    
    spring.jpa.hibernate.ddl-auto=update
    spring.datasource.url=jdbc:mysql://database:3306/Raspinloop
    spring.datasource.username=root
    spring.datasource.password=example
    
    logging.level.root = INFO
    logging.level.org.springframework = INFO
    logging.level.org.raspinloop = TRACE

see [Setup Docker-compose](Setup-Docker-Compose) to know how to setup the required containers to start this service.