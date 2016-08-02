Stucco Roadmap
===============

### Version 1.0 (Completed Spring 2016)
1. ~~Write full integration tests~~
1. ~~Test OrientDB and in-memory database connection~~
1. ~~Finish STIX integration into the UI~~
1. ~~Finish STIX alignment~~
1. ~~Finish new entity extraction implementation~~
1. ~~Update dev-setup to utilize new features and packages~~
1. ~~Provide RPM Packages~~

### Version 1.1 (Planned Summer 2016)
1. ~~Add database connection for Postgres~~
1. Add VMware images to Atlas
1. Provide DEB Packages
1. Provide packages on Github Releases
1. Update Stanford demo
1. Update [docs](https://github.com/stucco/docs/wiki)

### Version 1.2 (Planned Fall 2016)
1. Update ansible roles to support CentOS
1. Automate RPM and DEB Packaging
1. Reduce RPM and DEB file size (by reducing JAR size)
1. Update packer and vagrant scripts
1. Automate vagrant and packer build process
1. Transition UI to React/Redux
1. Improve UI error handling
1. Transition from SupervisorD to systemd
1. Add TTL option to high-volume data types in knowledge graph
1. Add option to use Kafka as message queue

### Version 1.3 (Planned Winter 2016)
1. Improved Relation Extraction
1. Improved testing for Entity and Relation extraction
1. Improved logging & log configuration
1. Improved Provonance for knowledge graph contents
1. Complete comparison of graph data stores
1. Short paper on comparison of graph data stores
1. Replace document-service with Elasticsearch ([mapper attachments plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/2.2/mapper-attachments.html))

### Roadmap to Version 2.0
1. Write a full NLP paper
1. Write alignment paper
1. Write a Stucco system paper
1. Make demo / movie
1. Integrate with external data sources (e.g. Splunk)
1. Integrate with ticketing system to demonstrate API
1. Improve UI
	* Add feature to edit graph from the UI (student project)
	* "Browse" interface (vs current "search" interface)
	* Graph visualization to support new use cases
1. Information extraction feedback loop (student project)
	* Separate info extraction UI
	* API for MEM trainer (UI -> MEM trainer)
	* MEM trainer
	* Active learning for document prioritization
1. Stix 2.0 support