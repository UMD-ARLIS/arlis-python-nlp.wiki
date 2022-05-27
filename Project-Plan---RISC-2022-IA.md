## Need
### Needs for Knowledge Management
With an increased wealth of public reports about world events in both news and social media, analysts who use reports to summarize trends for policymakers are challenged to absorb and reason over large swaths of reports in timely ways. To reduce this burden, there is an increased interest in knowledge management technologies to create explicitly structured representations of document data (e.g., [knowledge graphs](https://en.wikipedia.org/wiki/Knowledge_graph), [semantic web](https://en.wikipedia.org/wiki/Semantic_Web)); these allow data-driven inferences across documents, entities, objects, and properties nested within these structures. Beyond this, commonly curated and archived knowledge bases allow for interoperability across analysts and purposes. 

### Capability Gaps
To realize effective, interoperable knowledge management, data needs be extracted from documents and lifted into an explicit ontology that gives the graph its structure. Extraction is non-trivial; while many well known programmatic (e.g., [nltk](https://www.nltk.org/)) and referential (e.g., [wordnet](https://wordnet.princeton.edu/)) utilities exist in wide usage, they require significant training and adaptation for use in specific domains, and for rapid deployment in document processing pipelines. Without effective, easy to deploy programmatic extraction capabilities, document ingest requires highly manual annotation or reliance on crowd-sourced labeling.

## Objective

2022 ARLIS RISC interns will develop a series of Python libraries for extracting essential information from news reports about events that will bootstrap larger endeavors for creating knowledge graphs. These multi-purpose libraries will utilize existing, open-source utilities, adapting them to extract information critical for indexing and lifting document data into larger ontologies. Examples include: extracting named organizations in ways that support authoritative indexing, sentiment-analysis like methods for establishing the severity of incidents, syntactical parsing for understand passive/active relationships (e.g., who did what to whom); and other specialized libraries specific to use cases. 

## Approach

2022 ARLIS RISC Students will work with existing open-source libraries to develop modular, and highly customizable extraction libraries. We will use a growing corpus of news reports characterizing AI Incidents across the globe (see [AIID](https://incidentdatabase.ai/?lang=en)). Given the variety of different classes of AI Incidents and the timeliness of the topic for global policy, this will serve as our driving use-cases. All libraries will be tested within an existing NLP extraction pipeline, allowing for evaluation of libraries, as well as a method for testing their ease of deployment in similar pipelines developed using open-source capabilities. ARLIS RISC Interns will:

- Utilize open-source utilities 
- Existing data available open source related to Artificial Intelligence Incidents 
- Test the accuracy, reliability, and deployability of libraries within existing NLP pipelines

### Assumptions:

1. 2022 ARLIS RISC interns will use existing utilities (e.g., [nltk](https://www.nltk.org/), [wordnet](https://wordnet.princeton.edu/))
1. 2022 ARLIS RISC interns will work directly with AIID leadership to understand needs for knowledge management in the AI Incident Use-Case
1. 2022 ARLIS RISC interns will have direct access to the AIID data through [public repositories](https://github.com/responsible-ai-collaborative/aiid)
1. 2022 ARLIS RISC interns will have access to a working taxonomy for [AI incidents](https://incidentdatabase.ai/taxonomy/cset) ontology for Adversarial AI-related incidents (see [ATLAS](https://atlas.mitre.org/) w/ engagement from developers (MITRE) 
1. 2022 ARLIS RISC interns will have access to [existing NLP processing pipelines](https://github.com/UMD-ARLIS/tika-document-ingest) and technical support from ARLIS staff.

## Tasks:

...

| Task | Description | Accountable | Manager |
|---|---|---|---|
| name | descr. | `githubId`, | `  |


## Milestones:

| Task | Description | Entrance | Exit | Date |
|---|---|---|---|---|
|  |  |  |  | |


## References:
1. [chinese-centric KG resources](https://github.com/shaoxiongji/knowledge-graphs)
1. [general KG resources](https://github.com/sindresorhus/awesome#readme)
1. [organization extraction on AIID](https://github.com/UMD-ARLIS/AIID_KnowledgeGraph/tree/main/NLP-Extraction)