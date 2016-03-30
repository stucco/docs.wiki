Stucco Roadmap
===============

### Roadmap to Version 1.0
1. Write full integration tests
2. ~~Test OrientDB and in-memory database connection~~
3. Implement Titan database connection
4. ~~Finish STIX integration into the UI~~
5. ~~Finish STIX alignment~~
6. ~~Finish new entity extraction implementation~~
7. Replace document-service with Elasticsearch ([mapper attachments plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/2.2/mapper-attachments.html))
8. Update dev-setup to utilize new features and packages
9. Finish Linux packages
10. Update Stanford demo
11. Make demo / movie
12. Update [docs](https://github.com/stucco/docs/wiki)

### Roadmap to Version 2.0
1. Write a full NLP paper
2. Write a Stucco paper
3. Docker container
4. Deploy to cloud
5. Improve UI (use React/Redux)
6. Add feature to edit graph from the UI
7. Integrate with external data sources (e.g. Splunk)
8. Add database connection for Elasticsearch Graph API, Postgres or MariaDB
9. Information extraction feedback loop
	* Separate info extraction UI
	* API for MEM trainer (UI -> MEM trainer)
	* MEM trainer
	* Active learning for document prioritization