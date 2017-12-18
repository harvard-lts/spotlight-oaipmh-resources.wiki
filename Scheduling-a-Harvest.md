In order to schedule a harvest, you will need the URI, set name, and a YAML file of mappings.  There is a sample one under the config directory.  You can add a new YAML file _**or overwrite one with the same name**_ by selecting 'New Mapping File' from the mapping file dropdown.

[[resources/oai screenshot.png]]

## Workflow
Once 'Add MODS items' is clicked, the job is scheduled into the background job queue.  We work with the delayed_jobs queue so it is inserted into the delayed_jobs table.  The background process picks up the job and runs the OaipmhBuilder (a subclass of [SolrDocumentBuilder](https://github.com/projectblacklight/spotlight/blob/master/app/services/spotlight/solr_document_builder.rb)) on it.

[[resources/Workflow.png]]