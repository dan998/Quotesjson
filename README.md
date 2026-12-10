# Quotes JSON Data

A small JSON data repository containing quote and poem entries grouped into categories.

## Data structure

The checked-in qoutes.json file groups entries under category keys such as:

- Love
- Poem
- Nature
- Motivation

Each entry contains a title, quote, and author field.

## Use

The file can be consumed by a web or application project that reads JSON. The filename is currently spelled qoutes.json; keep that exact spelling when referencing it unless the file is renamed.

## Validation

Validate the file before using it in an application:

~~~bash
python -m json.tool "qoutes.json"
~~~

The current checked-in data should be validated before integration; malformed JSON (for example, trailing commas) will prevent standard JSON parsers from loading it.

## Scope

This repository currently contains the data file rather than a complete application or a documented build system.
