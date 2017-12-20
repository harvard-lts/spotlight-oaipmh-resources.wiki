Currently Spotlight allows you to view the indexing status from the Dashboard.  Harvard's forked version of Spotlight has a [branch](https://github.com/harvard-library/spotlight/tree/log_entries) with modification to this to allow other background jobs to display their status as well.  Below is a sample of what the modified status display looks like.  
Two visible changes: 
1. The word 'reindexing' has been removed to allow a more generic display of any job.
2. The display now includes a 'Job Type' that displays which type of background job was running (currently this is only Reindexing and Harvesting).

[[resources/job_status.png]]

To use this display, users need the [Harvard forked Spotlight log_entries branch](https://github.com/harvard-library/spotlight/tree/log_entries) and the [Spotlight Oaipmh Harvester job_entry branch](https://github.com/harvard-library/spotlight-oaipmh-resources/tree/job_entry).

When using the forked version of Spotlight, make sure to run the migrations to update the log entries database tables.

Ideally, the Spotlight 'log_entries' branch will get pushed into the main Spotlight repo via a pull request but currently isn't ready for that due to lack of tests. 