# Generating and Deploying Serializations

## Overview

The goal is to maintain each vocabulary resource in one format only, and then to generate all required serializations from it.
For example, the essglobal classes and properties are maintained in a turtle representation, and RDF/XML is generated from this using [`rapper`](http://librdf.org/raptor/rapper.html).

The current version of the essglobal vocabulary is dereferenced using the base URI `http://purl.org/essglobal/vocab`.
We may also want to be able to test changes to the vocabulary using the base URI `http://purl.org/essglobal/test/vocab`.
For this to be consistent, we need to modify the base URI wherever it appears in the RDF resources that define the vocabulary.
So, before generating all required serializations from the turtle representation, we first perform an appropriate substitution of the base URI.

## Implementation

These process are controlled by a makefile (currently in the `generators` directory of the code repository, but this may change faster than this wiki is updated!).

### Dependencies

The makefile has been tested using GNU Make 3.81 only.

The [`rapper`](http://librdf.org/raptor/rapper.html) tool is required.

## Generating serializations
Use the makefile:
```bash
make generate-vocab tgt_version=experimental
```

## Deploying serializations
Use the makefile:
```bash
make deploy tgt_version=experimental server=test

