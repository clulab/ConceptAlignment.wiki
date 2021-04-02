# Metadata
SuperMaaS requires modelers to provide JSON data for each model and datacube they provide for registration in SuperMaaS. Metadata should be according to the schemas outlined in this document.

**Change log**: [See here](#change-log)

**Metadata validation**: [See here for instructions](https://gitlab-ext.galois.com/world-modelers/galois-internal/supermaas/-/tree/master/supermaas/supermaas/validation)

**Feature request**: To request new features / fields for metadata, [create an issue here](https://gitlab-ext.galois.com/world-modelers/galois-internal/supermaas/-/issues/new?issuable_template=Metadata) using the description template `Metadata`.

___
___

[Model Metadata Schema](#model-metadata-schema)
- [name](#model-name)
- [description](#model-description)
- [status](#model-status)
- [image](#model-image)
- [tags](#model-tags)
- [maintainer](#model-maintainer)
    - [name](#model-maintainer-name)
    - [email](#model-maintainer-email)
    - [organization](#model-maintainer-organization)
    - [website](#model-maintainer-website)
- [parameters](#model-parameters)
    - [name](#model-parameters-name)
    - [description](#model-parameters-description)
    - [depends_on](#model-parameters-dependson)
    - [type](#model-parameters-type)
    - [choices](#model-parameters-choices)
    - [min](#model-parameters-min)
    - [max](#model-parameters-max)
    - [boundary](#model-parameters-boundary)
    - [default](#model-parameters-default)
    - [tags](#model-parameters-tags)
- [outputs](#model-outputs)
    - [name](#model-outputs-name)
    - [description](#model-outputs-description)
    - [type](#model-outputs-type)
    - [units](#model-outputs-units)
    - [units_description](#model-outputs-unitsdescription)
    - [tags](#model-outputs-tags)

[Datacube Metadata Schema](#datacube-metadata-schema)
- [description](#cube-description)
- [tags](#cube-tags)
- [parameters](#cube-parameters)
- [independent_vars](#cube-independentvars)
- [dependent_vars](#cube-dependentvars)

[Mapping parameter/output types to equivalent JSON](#Mapping)
___
___

## <a id="model-metadata-schema">Model Metadata Schema</a>
Model metadata should have the following fields:

### <a id="model-name">`name`</a>
The name of the model. Typically 1-3 words. This will show up in the SuperMaaS UI home page.
- Requirement: **Required**
- Type: `str`
- Examples:
    - `"Drought Indices Model"`
    - `"malnutrition"`
___

### <a id="model-description">`description`</a>
Describe your model, what it does, the underlying mechanisms of its working, how much time it takes to run, and include links and other useful information which you feel the user should know. Typically a small paragraph. Think of this as a concise README for your model.
- Requirement: *Optional* (highly recommended)
- Type: `str`
- Examples:
    - `"The Decision Support System for Agrotechnology Transfer (DSSAT) comprises dynamic crop growth simulation model for over 40 crops. The model simulates growth development; and yield as a function of the soil-plant-atmosphere dynamics. This model may take up to an hour to run."`
    - `"Kimetrica hydrology model. For more details, please see 'https://gitlab.com/kimetrica/darpa/darpa/-/tree/master/models/hydrology_model'."`
___

### <a id="model-status">`status`</a>
Mark your model as `"current"` if it is runnable. Mark it as `"not-runnable-current"` if it is not runnable within SuperMaaS, but pre-generated datacubes exist.
- Requirement: *Optional*
    - If provided, must be one out of:
        - `"current"`
        - `"faulty"`
        - `"not-runnable-current"`
        - `"runnable-deprecated"`
        - `"not-runnable-deprecated"`
    - If not provided, we will mark your model as applicable
- Type: `str`
___

### <a id="model-image">`image`</a>
Name of Docker image of your model.
- Requirement: *Optional*
    - If your model is Dockerized, provide the `<imagename>` of your model. If it exists in Dockerhub, we should be able to pull the image via `docker pull <imagename>`.
    - You do not need to provide this field if your image is not Dockerized, or marked as status `"not-runnable-current"`.
- Type: `str`
- Example: `"dssat/dssat-csm"`
___

### <a id="model-tags">`tags`</a>
Any tags you wish to apply to the model.
- Requirement: *Optional*
- Type: `List[str]`
- Example: `["kimetrica","population","ethiopia"]`
___

### <a id="model-maintainer">`maintainer`</a>
Details of the creator(s) / maintainer(s) of the model, i.e. your details!
- Requirement: *Optional*
- Type: `Dict`
    - Keys: `str`
    - Values: `str`
- Example:
```
{
    "name": "Marty Landsfeld",
    "email": "marty.landsfeld@ucsb.edu",
    "organization": "University of California, Santa Barbara",
    "website": "https://www.chc.ucsb.edu/data/chirps"
}
```

The subfields are:

#### <a id="model-maintainer-name">`name`</a>
Name of modeler.
- Requirement: *Optional*
- Type: `str`
- Example: `"Marty Landsfeld"`

#### <a id="model-maintainer-email">`email`</a>
Email id of modeler.
- Requirement: *Optional*
- Type: `str`
- Example: `"marty.landsfeld@ucsb.edu"`

#### <a id="model-maintainer-organization">`organization`</a>
Organization to which modeler belongs / which developed the model.
- Requirement: *Optional*
- Type: `str`
- Example: `"University of California, Santa Barbara"`

#### <a id="model-maintainer-website">`website`</a>
Website of the *model* (not your personal website!). This may be a repository containing the source code for the model.
- Requirement: *Optional*
- Type: `str`
- Example: `"https://www.chc.ucsb.edu/data/chirps"`
___

### <a id="model-parameters">`parameters`</a>
The parameters your model exposes. These are the inputs users will provide when running your model.
- Requirement: **Required** (define as a blank list if no parameters are exposed)
- Type: `List[Dict]`
    - Cardinality of the list must be equal to the number of parameters exposed.
    - The dictionary for each element of the list describes one parameter.
- Example:
```
[
    {
        "name": "my_string",
        "description": "This is a freeform string parameter that can take any value",
        "type": "str",
        "default": "foo",
        "tags": ["tag1","tag2","tag3"]
    },
    {
        "name": "my_int",
        "description": "This is an integer parameter with a list of choices",
        "type": "int",
        "choices": [5,10,15,20],
        "default": 10
    },
    {
        "name": "my_float",
        "description": "This is a float parameter with range. It depends on my_int and my_string",
        "type": "float",
        "depends_on": {
            "my_int": "Must be <= my_int",
            "my_string": "Must be positive if my_string starts with a vowel"
        },
        "min": -5,
        "max": 16.25,
        "default": 0.5
    },
    {
        "name": "start_date",
        "description": "This is a date parameter with range.",
        "type": "date",
        "min": "2018-01-01",
        "max": "2018-12-31",
        "default": "2018-07-01"
    },
    {
        "name": "end_datetime",
        "description": "This is a datetime parameter with choices. Note how the depends_on field is specified here w.r.t start_date, but the converse dependency is not specified in start_date.",
        "type": "datetime",
        "choices": ["2018-06-01T12:34:56+11:00","2018-12-01T12:34:56-05:00","2019-03-11T12:34:56Z"],
        "depends_on": {
            "start_date": "Must be >= start_date"
        },
        "default": "2019-03-11T12:34:56Z"
    },
    {
        "name": "my_longlat",
        "description": "This is a longlat parameter with boundary. Note that any value provided without the decimal point will be internally converted to float.",
        "type": "longlat",
        "boundary": [[1,1],[-1.0,1.5],[1,-1.5],[-2,-3]],
        "default": [0,0.0]
    },
    {
        "name": "my_boolean",
        "type": "boolean",
        "default": true
    }
]
```

The subfields of **each dictionary** are:

#### <a id="model-parameters-name">`name`</a>
Name of parameter. Give a descriptive name to make it easy for users to understand what the parameter does.
- Requirement: **Required**
- Type: `str`
- Example: `"rainfall_scenario"`

#### <a id="model-parameters-description">`description`</a>
Describe the parameter.
- Requirement: *Optional* (highly recommended)
- Type: `str`
- Example: `"This parameter models the amount of rainfall over a period of time."`

#### <a id="model-parameters-dependson">`depends_on`</a>
A dictionary where the keys are names of other parameters the current parameter depends on, and the corresponding values are strings describing the dependency. When users run our model, the parameters will be ordered from most independent to most dependent, and the dependencies will be displayed as guidelines only (they are not programmatically enforced).
- Requirement: *Optional*. Only required if the parameter has dependencies
    - **Invalid** if a key does not match the `name` of another parameter.
    - **Invalid** if a key is the `name` of this parameter. In other words, a parameter cannot deped on itself.
    - *Note*: If 2 parameters depend on each other, only use this field for one of them, not both.
- Type: `Dict`
    - Keys: `str`
    - Values: `str`
- Example:
```
{
    "start_date": "Must be >= start_date",
    "rainfall_scenario": "Must be after 2018-03-01 if rainfall_scenario is low"
}
```

#### <a id="model-parameters-type">`type`</a>
The type of value the parameter can take.
- Requirement and examples: **Required**, must be one out of:
    - `"int"` : Positive, negative, or zero integer. Example: `5`
    - `"float"` : Positive, negative, or zero floating point number. Example: `-2.6`
    - `"str"` : String. Example: `"foo"`
    - `"datetime"` : ISO-8601 formatted date and time, i.e. "YYYY-MM-DDThh:mm:ssTZD", where TZD is time zone designator. *Note that the actual value will be a string even when the type is `"datetime"`*. Example: `"1994-11-05T08:15:30-05:00"`.
    - `"date"` : ISO-8601 formatted date, i.e. "YYYY-MM-DD". *Note that the actual value will be a string even when the type is `"date"`*. Example: `"1994-11-05"`.
    - `"time"` : ISO-8601 formatted time, i.e. "hh:mm:ssTZD", where TZD is time zone designator. *Note that the actual value will be a string even when the type is `"time"`*. Example: `"08:15:30-05:00"`.
    - `"longlat"` : A **coordinate**, i.e. a list of 2 float numbers denoting longitude and latitude. *Note that longitude comes first*. Example: `[34.23, -7.67]`.
    - `"binary"` : A URI representing a binary file stored within SuperMaaS. *Note that the actual value will be a string containing the URI*. Example: `"s3://binaryfiles/foo.png"`.

      `"binary"` is only intended for files within SuperMaaS, not files stored elsewhere (e.g., a public URL). For other files, it is recommended to use `"str"` instead.
    - `"boolean"` : A boolean value, either `true` or `false`.
    - `"datacube"` : A datacube. This is primarily used when the model is a transform. *Note that the actual value will be an integer indicating the id/index of the datacube*.
- Type: `str`

### Mapping
Note that JSON only supports integer, floating point, string and boolean true/false values. Thus, this is the mapping between `type` of parameter and type of its actual value:
- `"int"`, `"datacube"` : `int`
- `"float"` : `float`
- `"str"`, `"datetime"`, `"date"`, `"time"`, `"binary"` : `str`
- `"longlat"` : `List[float,float]`
- `"boolean"` : `boolean`

#### <a id="model-parameters-choices">`choices`</a>
Include this field to make any parameter become categorical, i.e. restrict its value to within a list of choices.
- Requirement: *Optional*
    - **Invalid** for `type`s `"binary"` and `"datacube"`.
    - **Invalid** for `type` `"boolean"`. A `boolean` parameter is already assumed to have choices `true` and `false`.
- Type: `List[mapped_type]`, where `mapped_type` is what the `type` of parameter maps to ([see mapping](#Mapping))
- Examples:
    - For `type` `"int"` : `[3,5,7,9,15]`
    - For `type` `"str"` : `["foo","bar","baz"]`
    - For `type` `"date"` : `["2019-01-01","2019-02-01","2019-03-15","2019-06-06"]`
    - For `type` `"longlat"` : `[[4.5,-0.77],[-87.66,43.59]]`

#### <a id="model-parameters-min">`min`</a>
Minimum possible value of parameter.
- Requirement:
    - **Required** for `type`s `"int"`, `"float"`, `"datetime"`, `"date"`, `"time"` if `choices` is not defined. If `choices` is defined, `min` becomes redundant.
    - **Invalid** for `type`s `"str"`, `"longlat"`, `"binary"`, `"boolean"`, `"datacube"`.
    - Value for `min` must be less than or equal to `max`
- Type: `mapped_type`, where `mapped_type` is what the `type` of parameter maps to ([see mapping](#Mapping))
- Examples: See the examples for different `type`s [here](#type)

#### <a id="model-parameters-max">`max`</a>
Maximum possible value of parameter.
- Requirement:
    - **Required** for `type`s `"int"`, `"float"`, `"datetime"`, `"date"`, `"time"` if `choices` is not defined. If `choices` is defined, `max` becomes redundant.
    - **Invalid** for `type`s `"str"`, `"longlat"`, `"binary"`, `"boolean"`, `"datacube"`.
    - Value for `max` must be greater than or equal to `min`
- Type: `mapped_type`, where `mapped_type` is what the `type` of parameter maps to ([see mapping](#Mapping))
- Examples: See the examples for different `type`s [here](#type)

#### <a id="model-parameters-boundary">`boundary`</a>
Boundary of a `longlat` parameter. This is a list of coordinates defining a polygon such that the actual value of the parameter must be from *on or inside* this polygon.
- Requirement:
    - **Required** for type `"longlat"` if `choices` is not defined. If `choices` is defined, `boundary` becomes redundant.
    - **Invalid** for all `type`s except `longlat`.
    - Must obey [RFC 7946 standards](https://tools.ietf.org/html/rfc7946#section-3.1.6):
      - Must have at least 4 coordinates
      - Must have last coordinate equal to first coordinate, so as to close the polygon
      - Recommended to follow counter-clockwise ordering
- Type: `List[[float,float]]`
- Example (unit square): `[[1,1],[-1,1],[-1,-1],[1,-1],[1,1]]`

#### <a id="model-parameters-default">`default`</a>
The default value of the parameter.
- Requirement: **Required** for all `type`s *except* `"binary"` and `"datacube"`
    - Must be present in `choices`, if `choices` is defined
    - Must be within range defined by `min` and `max`, if `min` and `max` are defined
    - Must be inside polygon defined by `boundary`, if `boundary` is defined
    - Must be either `true` or `false` if `type` is `boolean`
- Type: `mapped_type`, where `mapped_type` is what the `type` of parameter maps to ([see mapping](#Mapping))
- Examples:
    - For `type` `"int"` : `10`
    - For `type` `"str"` : `"foo"`
    - For `type` `"date"` : `"2017-12-31"`
    - For `type` `"longlat"` : `[34.23, -7.67]`

#### <a id="model-parameters-tags">`tags`</a>
Any tags you wish to apply to the parameter.
- Requirement: *Optional*
- Type: `List[str]`
- Example: `["rainfall","categorical"]`
___

### <a id="model-outputs">`outputs`</a>
The datacubes your model produces and the output columns in each, as a list of lists of dicts.
- Requirement: **Required** (define as a blank list if no cubes are produced)
- Type: `List[List[Dict]]`
    - Cardinality of the outer list must be equal to the number of cubes produced.
    - Cardinality of each inner list must be equal to the number of columns in that cube.
    - Each element of the innermost dicts will describe one output column.
- Example:
```
[
    [
        {
            "name": "timestamp",
            "description": "When the treatment was applied",
            "type": "datetime",
            "tags": ["ISO-8601"]
        },
        {
            "name": "precipitation_amt",
            "description": "This column lists the actual rainfall received by the area",
            "type": "float",
            "units": "mm",
            "units_description": "millimeters",
            "tags": ["drought"]
        },
        {
            "name": "gam_number",
            "description": "Global Acute Malnutrition cases",
            "type": "int",
            "units_description": "no unit"
        }
    ],
    [
        {
            "name": "country",
            "description": "Which country the vaccine was applied in",
            "type": "str"
        },
        {
            "name": "covid_cases",
            "description": "Covid-19 cases after applying vaccination",
            "type": "int",
            "tags": ["vaccination","pfizer"]
        }
    ]
]
```

The subfields of **each dictionary** are:

#### <a id="model-outputs-name">`name`</a>
Name of output column.
- Requirement: **Required**
- Type: `str`
- Example: `"precipitation_amt"`

#### <a id="model-outputs-description">`description`</a>
Describe the output column.
- Requirement: *Optional* (highly recommended)
- Type: `str`
- Example: `"This column lists the actual rainfall received by the area."`

#### <a id="model-outputs-type">`type`</a>
The type of values in the output column.
- Requirement: **Required**, must be one out of the [same list of types](#type) for `parameters` *except* for `datacube`.
- Type: `str`

#### <a id="model-outputs-units">`units`</a>
Units for the values, if any.
- Requirement: *Optional*
- Type: `str`
- Example: `mm`

#### <a id="model-outputs-unitsdescription">`units_description`</a>
Further describe units for the values, if required.
- Requirement: *Optional*
- Type: `str`
- Example: `millimeters`

#### <a id="model-outputs-tags">`tags`</a>
Any tags you wish to apply to the output column.
- Requirement: *Optional*
- Type: `List[str]`
- Example: `["drought"]`
___
___

## <a id="datacube-metadata-schema">Datacube Metadata Schema</a>
Pre-generated datacube metadata should have the following fields:

### <a id="cube-description">`description`</a>
Describe the cube, how it was generated and other useful information which you feel the consumer should know. Think of this as a concise README for your datacube.
- Requirement: *Optional*
- Type: `str`
- Example:
    - `"This cube is for the Kimetrica malnutrition model in Ethiopia when dealing with the drought scenario during May-August in 2018."`
___

### <a id="cube-tags">`tags`</a>
Any tags you wish to apply to the cube.
- Requirement: *Optional*
- Type: `List[str]`
- Example: `["dry season","historical data","ethiopia"]`
___

### <a id="cube-parameters">`parameters`</a>
The parameter values used to generate the cube. All cubes must have a model associated with them, as per the [guidelines on pre-generated cubes](https://gitlab-ext.galois.com/world-modelers/galois-internal/supermaas/-/blob/master/docs/pregen-datacubes.md).
- Requirement:
    - **Required**
- Type: Dict
    - Keys: `str`
        - The set of keys must exactly match the parameter names defined in `parameters` of the corresponding model metadata.
    - Values: `mapped_type`, where `mapped_type` is what the `type` of the parameter in the key maps to ([see mapping](#Mapping)).
        - These are the actual values of the parameters used to generate the cube.
        - They must obey the constraints defined in `parameters` of the corresponding model metadata.
    - The cardinality (number of `key`:`value` pairs) of the dictionary must be equal to the number of parameters exposed by the model.
- Example (corresponds to [example for model `parameters`](#model-parameters)):
```
{
    "my_string": "bar",
    "my_int": 20,
    "my_float": 0.5,
    "start_date": "2018-11-11",
    "end_datetime": "2018-12-01T12:34:56-05:00",
    "my_longlat": [0.99,0.88],
    "my_boolean": true
}
```
___

### <a id="cube-independentvars">`independent_vars`</a>
The independent variables of the cube.
- Requirement:
    - **Required**, *unless* cube does *not* correspond to a model, i.e. it's a standalone cube.
    - If coming from a model, the elements of this list **must** be a subset of the [names of the output columns](#model-outputs-name) in the model metadata.
- Type: `List[str]`
- Example: `["timestamp","precipitation_amt"]`
___

### <a id="cube-dependentvars">`dependent_vars`</a>
The dependent variables of the cube.
- Requirement:
    - **Required**, *unless* cube does *not* correspond to a model, i.e. it's a standalone cube.
    - If coming from a model, the elements of this list **must** be a subset of the [names of the output columns](#model-outputs-name) in the model metadata.
    - Ideally, the union of `independent_vars` and `dependent_vars` should be same as the complete list of the [names of the output columns](#model-outputs-name) in the model metadata.
- Type: `List[str]`
- Example: `["gam_number"]`
___
___

## <a id="change-log">Change Log</a>

### <a id="change-log-3-1">[3.1] – 2021-03-11</a>

**Removed**
- The `version` field in model metadata is gone. SuperMaaS will automatically assign versions to models based on the guidelines [here](https://gitlab-ext.galois.com/world-modelers/galois-internal/supermaas/-/blob/master/docs/model-versioning.md). If your existing metadata had the `version` field, it is recommended (but not required) that you get rid of it.

### <a id="change-log-3-0">[3.0] – 2021-02-22</a>

**Removed**
- The `category` field in model metadata is gone. If desired, include categories as strings in the [`tags`](#model-tags) field.
- The [Google sheet]((https://docs.google.com/spreadsheets/d/1D8S-Z4reJmbb0b9NS-VmAC2bCVszi8cJmKj47tzOrMc/edit?usp=sharing)) from version [1.0] is outdated and **should not be used**.

**Changed**
- [`parameters`](#cube-parameters) in the cube metadata has been simplified to a dictionary of `{<param_name>: <param_value>}` pairs.

### <a id="change-log-2-2">[2.2] – 2021-02-18</a>

**Changed**
- The meaning of the [`binary`](#model-parameters-type) type has changed. Before,
  `binary` was intended to classify the raw contents of a binary file, but now
  it classifies a URI (e.g., `"s3://binaryfiles/foo.png"`) that represents a
  binary file that is stored within SuperMaaS. As a consequence, model
  parameters of type `binary` no longer require
  [`choices`](model-parameters-choices) or [`default`](model-parameters-default)s.

### <a id="change-log-2-1">[2.1] – 2021-01-29</a>

**Changed**
- [`boundary`](#model-parameters-boundary) for `longlat` parameters must follow [RFC 7946 standards](https://tools.ietf.org/html/rfc7946#section-3.1.6).

**Fixed**
- Values for `type` [`longlat`](#model-parameters-type) can now be entered as either integers or floats (previously a value such as `0` would have to be entered as `0.0`).


### <a id="change-log-2-0">[2.0] – 2021-01-11</a>

**Added**
- Support for free-form values for `type` [`str`](#model-parameters-type) for `parameters` and `outputs`. Strings can now contain any arbitrary value (previously they were limited to a list of choices).

**Changed**
- [`choices`](#model-parameters-choices) in model `parameters` can now be applied to any `type`, except for `boolean` and `datacube`.
- [`parameters`](#cube-parameters) field for cubes is now compulsory since all cubes must belong to some model (even if it is not runnable).

**Deprecated**
- The [Google sheet]((https://docs.google.com/spreadsheets/d/1D8S-Z4reJmbb0b9NS-VmAC2bCVszi8cJmKj47tzOrMc/edit?usp=sharing)) from version [1.0] is no longer maintained.


### <a id="change-log-1-0">[1.0] – 2020-12-07</a>

Final version for the World Modelers December experiment ending on 2020-12-10. Can also be found in [this Google Sheet](https://docs.google.com/spreadsheets/d/1D8S-Z4reJmbb0b9NS-VmAC2bCVszi8cJmKj47tzOrMc/edit?usp=sharing).

___
