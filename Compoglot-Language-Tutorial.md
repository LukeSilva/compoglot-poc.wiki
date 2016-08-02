# Basic Concepts

The compoglot language is build upon three different structures, the group, list and definition.  These structures may have a preceding name/identifier consisting of alphanumeric characters. The group is identified by the characters '{' and '}', lists are identified by '[' and ']' and definitions are identified by the characters '(' and ')'

Example

`
;Group
{ element() list[] }

;A list
Subject[{ element() element() }, {element() element() } ]

;A Definition
SentenceType(5)
`