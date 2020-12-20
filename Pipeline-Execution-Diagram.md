# Diagram

![Pipeline Execution Diagram](https://raw.githubusercontent.com/stonezhong/DataManager/master/docs/images/pipeline_diagram.png)

# Execution object has "context"
* The "context" is a JSON object
* Pipeline can access the execution's context.
    * Pipeline's task's parameter is template (jinja template), execution's context will be used to render the template
