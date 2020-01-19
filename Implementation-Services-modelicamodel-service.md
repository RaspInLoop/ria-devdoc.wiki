# ria-modelicamodel-service
code: [ria-modelicamodel-service](https://github.com/RaspInLoop/ria-modelicamodel-service)

Components are the building blocks to use for building model. Thoc component are store in our database but they are imported from a [OpenModelica library](https://openmodelica.org/).

This service convert the component as described in the openModelica Library into a json format known by RaspInLoop.
This is a REST endpoint exposed in `http://127.0.0.1:8080/api/modelica/`

