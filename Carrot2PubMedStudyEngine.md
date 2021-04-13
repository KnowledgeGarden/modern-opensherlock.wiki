### [Repo](https://github.com/KnowledgeGarden/Carrot2PubMedStudyEngine)
### Description
This is a study engine. When provided a text file list of topics, the system queries the Carrot2 clustering search engine, which has been modified to download the XML documents for each hit. It does not download redundant hits.
Those XML files are then fed into tqos-asr2-document-reader which then converts them to JSON objects ready to be converted into IDocuments, which starts the reading process.