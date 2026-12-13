# WEEK 3 – NLP EVENT VALIDATION, NORMALIZATION AND FEATURE PREPARATION

During Week 3, I focused on improving the NLP event-processing pipeline and preparing structured disruption event data for graph integration and downstream GNN processing.

- Reviewed the five structured disruption events generated from historical supply chain news articles.
- Developed `validate_events.py` to check required fields, duplicate event IDs, publication dates and entity structures.
- Implemented validation checks for country impact status, relationship eligibility and supporting evidence.
- Developed `normalize_events.py` to clean text fields and standardize disruption category names.
- Preserved explicit and inferred entities, evidence and verification information during normalization.
- Generated the normalized output file `normalized_events.json`.
- Developed `build_event_features.py` to extract numerical features from the normalized disruption events.
- Generated 13 numerical event-level features, including publication year, disruption type count, affected country count, mentioned country count, port count and company mention count.
- Added evidence indicators, verified company count, missing confidence and severity indicators, and inferred entity count.
- Generated the feature output file `event_features.csv`.
- Created automated unit tests to verify feature extraction, evidence indicators, entity counts and missing-value handling.
- Maintained missing NLP confidence and disruption severity values without assigning unsupported scores.
- Prepared structured event-level feature data for future integration with the Graph Neural Network.

**Outcome:**

Successfully implemented the event validation, normalization and feature-generation stages of the NLP pipeline. Generated normalized event data and a structured CSV containing 13 numerical features for five disruption events, establishing the foundation for graph mapping and GNN integration.