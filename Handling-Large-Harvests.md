Extra large harvests may crash some systems.  The harvester has been set to handle this by allowing a default of 10,000 items through at a time before committing.  You can edit this number by creating an initializer that sets these values.  A sample initializer, spotlight_oaipmh_harvester.rb has the following settings:

`Spotlight::Oaipmh::Resources::Engine.config.oai_harvest_batch_max = 500
Spotlight::Oaipmh::Resources::Engine.config.solr_harvest_batch_max = 500`

This means that each harvester will process and commit 500 items at a time.