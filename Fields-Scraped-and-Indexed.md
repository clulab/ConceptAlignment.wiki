The top-down concepts live in [ontologies](https://github.com/WorldModelers/Ontologies), usually the [flat](https://github.com/WorldModelers/Ontologies/blob/master/wm_flat_metadata.yml) or [compositional](https://github.com/WorldModelers/Ontologies/blob/master/CompositionalOntology_v2.1_metadata.yml) ones.

The bottom-up formats and the data extracted for use in alignment is described in the tables below.  A sample version of the [scraped data](https://drive.google.com/drive/folders/1TL4AKrYKR7ieDr7mqvDFjiA30bogvqqQ?usp=sharing) can be downloaded.  

* Dojo ([Jataware](https://www.jataware.com/))
  * Indicator as [documented](https://github.com/uncharted-causemos/docs/blob/master/datacubes/indicator.schema.json) or [exemplified](https://github.com/uncharted-causemos/docs/blob/master/datacubes/indicator.example.json)
    | Field                  | Required for scrape | Used in index | Shown in output | Used internally |
    | ---------------------- | :-----------------: | :-----------: | :-------------: | :-------------: |
    | id                     | ✓                   |               | ✓               |                 |
    | name                   | ✓                   |               |                 |                 |
    | family_name            |                     |               |                 |                 |
    | description            | ✓                   | /             |                 |                 |
    | created_at             |                     |               |                 |                 |
    | category               | ?                   | /             |                 |                 |
    | maintainer             |                     |               |                 |                 |
    | data_paths             |                     |               |                 |                 |
    | tags                   | ?                   | ✓             |                 |                 |
    | geography              |                     |               |                 |                 |
    | period                 |                     |               |                 |                 |
    |                        |                     |               |                 |                 |
    | outputs                | -                   |               |                 |                 |
    | _.name                 | ✓                   |               | ✓               |                 |
    | _.display_name         | ✓                   | ✓             | ✓               |                 |
    | _.description          | ✓                   | ✓             | ✓               |                 |
    | _.type                 |                     |               |                 |                 |
    | _.unit                 |                     |               |                 |                 |
    | _.unit_description     |                     |               |                 |                 |
    | _.ontologies           |                     |               |                 |                 |
    | _.is_primary           |                     |               |                 |                 |
    | _.data_resolution      |                     |               |                 |                 |
    |                        |                     |               |                 |                 |
    | qualifier_outputs      | -                   |               |                 |                 |
    | _.name                 | ✓                   |               | ✓               |                 |
    | _.display_name         | ✓                   | ✓             | ✓               |                 |
    | _.description          | ✓                   | ✓             | ✓               |                 |
    | _.type                 |                     |               |                 |                 |
    | _.unit                 |                     |               |                 |                 |
    | _.unit_description     |                     |               |                 |                 |
    | _.ontologies           |                     |               |                 |                 |
    | _.related_features     |                     |               |                 |                 |

  scrape key: ✓ = required, ? = optional, - = organizational entry, / = used for specific API method

  * Model as [documented](https://github.com/uncharted-causemos/docs/blob/master/datacubes/model.schema.json) or [exemplified](https://github.com/uncharted-causemos/docs/blob/master/datacubes/model.schema.json).  The models are not presently scraped at all.
    | Field                  | Required for scrape | Used in index | Shown in output | Used internally |
    | ---------------------- | :-----------------: | :-----------: | :-------------: | :-------------: |
    | id                     |                     |               |                 |                 |
    | name                   |                     |               |                 |                 |
    | family_name            |                     |               |                 |                 |
    | description            |                     |               |                 |                 |
    | created_at             |                     |               |                 |                 |
    | category               |                     |               |                 |                 |
    | maintainer             |                     |               |                 |                 |
    | image                  |                     |               |                 |                 |
    | observed_data          |                     |               |                 |                 |
    | is_stochastic          |                     |               |                 |                 |
    | tags                   |                     |               |                 |                 |
    | geography              |                     |               |                 |                 |
    | period                 |                     |               |                 |                 |
    |                        |                     |               |                 |                 |
    | parameters             |                     |               |                 |                 |
    | _.name                 |                     |               |                 |                 |
    | _.display_name         |                     |               |                 |                 |
    | _.description          |                     |               |                 |                 |
    | _.type                 |                     |               |                 |                 |
    | _.unit                 |                     |               |                 |                 |
    | _.unit_description     |                     |               |                 |                 |
    | _.ontologies           |                     |               |                 |                 |
    | _.is_drilldown         |                     |               |                 |                 |
    | _.additional_options   |                     |               |                 |                 |
    | _.data_type            |                     |               |                 |                 |
    | _.default              |                     |               |                 |                 |
    | _.choices              |                     |               |                 |                 |
    | _.min                  |                     |               |                 |                 |
    | _.max                  |                     |               |                 |                 |
    |                        |                     |               |                 |                 |
    | outputs                |                     |               |                 |                 |
    | _.name                 |                     |               |                 |                 |
    | _.display_name         |                     |               |                 |                 |
    | _.description          |                     |               |                 |                 |
    | _.type                 |                     |               |                 |                 |
    | _.unit                 |                     |               |                 |                 |
    | _.unit_description     |                     |               |                 |                 |
    | _.ontologies           |                     |               |                 |                 |
    | _.is_primary           |                     |               |                 |                 |
    | _.additional_options   |                     |               |                 |                 |
    | _.data_resolution      |                     |               |                 |                 |
    | _.choices              |                     |               |                 |                 |
    | _.min                  |                     |               |                 |                 |
    | _.max                  |                     |               |                 |                 |
    |                        |                     |               |                 |                 |
    | qualifier_outputs      |                     |               |                 |                 |
    | _.name                 |                     |               |                 |                 |
    | _.display_name         |                     |               |                 |                 |
    | _.description          |                     |               |                 |                 |
    | _.type                 |                     |               |                 |                 |
    | _.unit                 |                     |               |                 |                 |
    | _.unit_description     |                     |               |                 |                 |
    | _.ontologies           |                     |               |                 |                 |
    | _.related_features     |                     |               |                 |                 |

  scrape key: ✓ = required, ? = optional, - = organizational entry, * = to be added

* SuperMaaS ([Galois](https://galois.com/)) as [documented](https://gitlab-ext.galois.com/world-modelers/galois-internal/supermaas/-/blob/master/docs/metadata.md) or from a [local copy](./SuperMaaS-Metadata)
  * Model
    | Field                  | Required for scrape | Used in index | Shown in output | Used internally |
    | ---------------------- | :-----------------: | :-----------: | :-------------: | :-------------: |
    | id                     | ✓                   |               | ✓               |                 |
    | created                | ✓                   |               |                 | ✓               |
    | name                   | ?                   |               |                 |                 |
    | tags                   | ?                   | ✓             |                 |                 |
    | description            | ✓                   |               |                 |                 |
    |                        |                     |               |                 |                 |
    | parameters             | -                   |               |                 |                 |
    | _.name                 | ✓                   |               | ✓               |                 |
    | _.tags                 | ?                   | ✓             |                 |                 |
    | _.description          | ?                   | ✓             | ✓               |                 |
    |                        |                     |               |                 |                 |
    | outputs                | -                   |               |                 |                 |
    | _.name                 | ✓                   |               | ✓               |                 |
    | _.tags                 | ?                   | ✓             |                 |                 |
    | _.description          | ?                   | ✓             | ✓               |                 |

  scrape key: ✓ = required, ? = optional, - = organizational entry

  * Cube
    | Field                        | Required for scrape | Used in index | Shown in output | Used internally |
    | ---------------------------- | :-----------------: | :-----------: | :-------------: | :-------------: |
    | id                           | ✓                   |               | ✓               |                 |
    | created                      | ✓                   |               |                 | ✓               |
    | name                         |                     |               |                 |                 |
    | tags                         | ?                   | ✓             |                 |                 |
    | description                  | ✓                   |               |                 |                 |
    |                              |                     |               |                 |                 |
    | parameters                   | -                   |               |                 |                 |
    | _.name                       | ✓                   |               | ✓               |                 |
    | _.description                | ?                   | ✓             | ✓               |                 |
    | _.tags                       | ?                   | ✓             |                 |                 |
    |                              |                     |               |                 |                 |
    | independent_vars             | -                    |               |                 |                 |
    | _.name                       | ✓                   |               | ✓               |                 |
    | _.description                | ?                   | ✓             | ✓               |                 |
    | _.tags                       | ?                   | ✓             |                 |                 |
    |                              |                     |               |                 |                 |
    | dependent_vars               | -                   |               |                 |                 |
    | _.name                       | ✓                   |               | ✓               |                 |
    | _.description                | ?                   | ✓             | ✓               |                 |
    | _.tags                       | ?                   | ✓             |                 |                 |

  scrape key: ✓ = required, ? = optional, - = organizational entry

* ISI ([Information Sciences Institute](https://www.isi.edu/), USC Viterbi) as [documented](https://datamart-upload.readthedocs.io/en/latest/)
  * Datamart
    | Field                        | Required for scrape | Used in index | Shown in output | Used internally |
    | ---------------------------- | :-----------------: | :-----------: | :-------------: | :-------------: |
    | dataset_id                   | ✓                   |               | ✓               |                 |
    | name                         | ✓                   |               |                 |                 |
    | description                  | ✓                   |               |                 |                 |
    | url                          | ✓                   |               |                 | ✓               |
    |                              |                     |               |                 |                 |
    | variable_id                  | ✓                   |               | ✓               |                 |
    | name                         | ✓                   |               | ✓               |                 |
    | description                  | ✓                   | ✓             | ✓               |                 |
