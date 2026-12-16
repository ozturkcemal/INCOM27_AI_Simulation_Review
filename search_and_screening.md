# Search and screening record

Database search run on 7 December 2026, for records indexed from 2016 to 2026, in Scopus and IEEE Xplore. The earliest counted study, a 2015 Winter Simulation Conference paper, is indexed under 2016.
The query has two parts joined by OR: part (i) combines AI terms with discrete-event simulation and operations terms; part (ii) captures studies in which AI generates a simulation model, including those that do not mention discrete-event simulation.

## Scopus (advanced search)

```
( TITLE-ABS-KEY ( ( "artificial intelligence" OR "machine learning" OR "deep learning" OR "generative artificial intelligence" OR "generative AI" OR "large language model*" OR LLM* OR "AI-assisted" OR "AI assisted" ) AND ( "discrete event simulat*" OR "discrete-event simulat*" ) AND ( "supply chain*" OR "supply chain simulation" OR "supply network*" OR SCOR* OR "SCOR model*" OR logistic* OR manufactur* OR warehouse* OR inventor* ) ) OR TITLE-ABS-KEY ( ( "large language model*" OR LLM* OR "generative AI" OR "generative artificial intelligence" OR GPT* OR ChatGPT OR "foundation model*" OR "model generation" OR "automatic generation" OR "automated generation" OR "automatically generat*" OR "auto-generat*" OR "model discovery" OR "model learning" OR "process mining" OR "code generation" OR "natural language" ) AND ( "simulation model*" OR "discrete event simulat*" OR "discrete-event simulat*" OR "digital twin*" OR "agent-based model*" OR "agent-based simulat*" OR "system dynamics" OR SimPy OR "simulation modelling" OR "simulation modeling" ) AND ( "supply chain*" OR "supply chain simulation" OR "supply network*" OR SCOR* OR "SCOR model*" OR logistic* OR manufactur* OR warehouse* OR inventor* OR production OR factory OR factories ) ) ) AND PUBYEAR AFT 2015 AND PUBYEAR BEF 2027
```

## IEEE Xplore (command search)

The IEEE Xplore results were retrieved in sub-searches of this query, then merged and de-duplicated.

```
( (( "All Metadata":"artificial intelligence" OR "All Metadata":"machine learning" OR "All Metadata":"deep learning" OR "All Metadata":"generative artificial intelligence" OR "All Metadata":"generative AI" OR "All Metadata":"large language model*" OR "All Metadata":LLM* OR "All Metadata":"AI-assisted" OR "All Metadata":"AI assisted" ) AND ( "All Metadata":"discrete event simulat*" ) AND ( "All Metadata":"supply chain*" OR "All Metadata":"supply chain simulation" OR "All Metadata":"supply network*" OR "All Metadata":SCOR* OR "All Metadata":logistic* OR "All Metadata":manufactur* OR "All Metadata":warehouse* OR "All Metadata":inventor* )) ) OR ( ( "All Metadata":"large language model*" OR "All Metadata":LLM* OR "All Metadata":"generative AI" OR "All Metadata":"generative artificial intelligence" OR "All Metadata":GPT* OR "All Metadata":ChatGPT OR "All Metadata":"foundation model*" OR "All Metadata":"model generation" OR "All Metadata":"automatic generation" OR "All Metadata":"automated generation" OR "All Metadata":"automatically generat*" OR "All Metadata":"auto-generat*" OR "All Metadata":"model discovery" OR "All Metadata":"model learning" OR "All Metadata":"process mining" OR "All Metadata":"code generation" OR "All Metadata":"natural language" ) AND ( "All Metadata":"simulation model*" OR "All Metadata":"discrete event simulat*" OR "All Metadata":"discrete-event simulat*" OR "All Metadata":"digital twin*" OR "All Metadata":"agent-based model*" OR "All Metadata":"agent-based simulat*" OR "All Metadata":"system dynamics" OR "All Metadata":SimPy OR "All Metadata":"simulation modelling" OR "All Metadata":"simulation modeling" ) AND ( "All Metadata":"supply chain*" OR "All Metadata":"supply chain simulation" OR "All Metadata":"supply network*" OR "All Metadata":SCOR* OR "All Metadata":"SCOR model*" OR "All Metadata":logistic* OR "All Metadata":manufactur* OR "All Metadata":warehouse* OR "All Metadata":inventor* OR "All Metadata":production OR "All Metadata":factory OR "All Metadata":factories ) )
```

## Record flow (Fig. 2 of the paper)

| Step | Records |
|---|---:|
| Identified in Scopus | 1,649 |
| Identified in IEEE Xplore | 1,171 |
| Records identified | 2,820 |
| Duplicates removed (27 within Scopus, 284 across databases) | 311 |
| Records screened (title, keywords and, where needed, abstract) | 2,509 |
| &nbsp;&nbsp;Abstracts read at screening | 654 |
| Excluded at screening | 2,438 |
| &nbsp;&nbsp;No AI-built simulation model | 2,149 |
| &nbsp;&nbsp;Model generated without AI | 80 |
| &nbsp;&nbsp;Not a research paper | 163 |
| &nbsp;&nbsp;Not in English | 46 |
| Records read in full (`full_text_records.csv`) | 71 |
| &nbsp;&nbsp;Counted studies | 28 |
| &nbsp;&nbsp;Reviews (background) | 24 |
| &nbsp;&nbsp;Excluded at full text | 18 |
| &nbsp;&nbsp;Generation study outside supply chain (multi-robot systems; not counted) | 1 |
| Counted studies from other sources (domain knowledge 2, citation tracking 2) | 4 |
| **Counted studies** (`counted_studies.csv`) | **32** |

Citation tracking covered the reference lists of Winter Simulation Conference papers from 2024 to 2026 (20 reports read). A study retrieved by the database search is credited to it, whatever route first brought it to our attention.

## Screening checks

One author screened all records; the other checked the provisional includes (agreeing on all but three, resolved by discussion) and, blind, 100 randomly drawn exclusions (agreeing on 92; none of the other eight met the inclusion criterion).
