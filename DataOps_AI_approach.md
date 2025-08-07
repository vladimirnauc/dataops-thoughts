## Comparison between DataOps with and without AI

### DataOps principles and rules

 ![What is DataOps](https://www.getdbt.com/_next/image?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fwl0ndo6t%2Fmain%2F4a5682d44d9f8b63ca3f5da115bcb613c3e7dc61-1618x854.png%3Ffit%3Dmax%26auto%3Dformat&w=3840&q=75)

- Steps of CICD pipeline
    - Plan
    - Develop
    - Test
    - Deploy
    - Operate
    - Observe
    - Discover
    - Analyze


In theory we can divide the cycle into two parts: <br>
    Development - [Plan, Develop, Test, Deploy] <br>
    Operation - [Operate, Observe, Discover, Analyze] <br>

    Plan - Gethering and planning requests and needs to change the code

---

### No AI approach - *soon to be legacy or maybe it already is*
    - Model Driven Development
    - DataOps SuitCase [GCFR, UDI, Jenkins pipelines]

Legacy approch with created environemnts:
Based on provided metadata and requestes manually building UDI templates (or any other accelerator) that generates artefacts for data transformation and by manually written jenkins pipeline deploye them to defined environment

*In case environment wasn't created, there was possible to generate code by UDI, that establish environment or destroy environment.*

---

### Approaches with AI in development

#### LLM is used as code accelerator during manual development


#### Agentic AI is used as engine during pipeline execution without human in the loop

---

### Approaches with AI in operation
  - 

#### 

---

### Glossary
    - CICD - Continues Integration Continues Development
    - LLM - Large Language Model
    - MCP - Model Context Protocol
