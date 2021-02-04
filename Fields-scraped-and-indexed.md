* SuperMaaS (Galois)
  * Model
    | Field                  | Scraped  | Indexed |
    | ---------------------- | -------- | ------- |
    | id                     | required |         |
    | created                | required |         |
    | name                   | optional | yes     |
    | description            | required | yes     |
    | parameters             | optional |         |
    | parameters.name        | required | yes     |
    | parameters.description | optional | yes     |
    | outputs                | optional |         |
    | outputs.name           | optional | yes     |
    | outputs.description    | optional | yes     |

  * Cube
    | Field                        | Scraped  | Indexed |
    | ---------------------------- | -------- | ------- |
    | id                           | required |         |
    | created                      | required |         |
    | name                         | optional | yes     |
    | description                  | required | yes     |
    | parameters                   | optional |         |
    | parameters.name              | required | yes     |
    | parameters.description       | optional | yes     |
    | independent_vars             | optional |         |
    | independent_vars._           | required | yes     |
    | dependent_vars               | optional |         |
    | dependent_vars._             | required | yes     |

* ISI (Information Sciences Institute, USC Viterbi)
  * Datamart