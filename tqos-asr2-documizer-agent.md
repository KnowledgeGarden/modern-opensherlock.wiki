### [Repo](https://github.com/KnowledgeGarden/tqos-asr2-documizer-agent)
### Description
Early art of the OpenSherlock ASR pipeline. Provides SQL access to the IDocument database.
Workflow is this:
1. Provide a JSON object in a specific format to this agent.
2. Convert that JSON object into an IDocument format
3. Persist that IDocument in its database
4. Send out the paragraphs to the rest of the system.

Those paragraphs are each sent to an external SpaCy server which returns the results in a large JSON object.
That JSONObject is then sent to tqos-asr2-biomedical-sentence-reader for further processing.