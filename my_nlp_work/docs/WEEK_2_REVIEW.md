# WEEK 2 – NLP DISRUPTION EVENT GENERATION AND ENTITY ANALYSIS

During Week 2, I focused on developing the initial NLP pipeline for AtmoGraph to convert historical supply chain disruption news into structured event data for supply chain graph modelling.

- Reviewed the five historical supply chain disruption news articles collected during Week 1.
- Analysed article metadata, including titles, descriptions, publication dates, locations, affected ports and company information.
- Developed the Python script `generate_events.py` to generate structured disruption events from the collected news data.
- Created the processed output file `disruption_events.json` containing structured information about each disruption event.
- Generated unique event IDs using the format `DISRUPTION_NEWS001`, `DISRUPTION_NEWS002`, and so on.
- Extracted and organised explicit entities, including minerals, countries, ports or facilities, and companies or organisations.
- Added supporting evidence for extracted entities to maintain traceability to the source article information.
- Categorised country impact status as `affected`, `mentioned_only`, or `uncertain`.
- Added impact evidence, impact notes and relationship eligibility fields to identify potential country relationships for graph integration.
- Included entity verification status to highlight company-level information requiring further confirmation from the full article.
- Avoided creating unsupported mineral and company relationships when the available information was insufficient.
- Kept NLP confidence and disruption severity values as null where they had not been calculated using a validated method.
- Performed structural validation of the generated NLP event data and checked the required fields.
- Organised the processed NLP output within the project directory and committed the implementation to GitHub.
- Updated the NLP event evidence and country impact information through subsequent commits and contributed changes that were merged into the team's main repository.

**Outcome:**

Successfully developed the initial NLP disruption event generation pipeline, producing structured event data with extracted entities, supporting evidence and country impact information. This established the NLP input foundation for the next stage of AtmoGraph, involving Neo4j graph ingestion and canonical node ID mapping.