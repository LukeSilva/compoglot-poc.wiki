# Basic Concepts

The compoglot language is build upon three different structures, the group, list and definition.  These structures may have a preceding name/identifier consisting of alphanumeric characters.


Groups have an opening '{' and a closing '}'. A group may contain other groups, lists or definitions, separated by whitespace. A group symbolizes a single object that is made up of multiple different objects. Eg: A Sentence is made up of verbs, adverbs etc.

Lists have an opening '[' and a closing ']'. A list may contain other groups, lists or definitions, separated by commas. A list symbolizes a single object that is made up of multiple objects of the same type. Eg: A subject is made up of multiple nouns.

Definitions have an opening '(' and a closing ')'. A definition contains a comma separated list of parameters.