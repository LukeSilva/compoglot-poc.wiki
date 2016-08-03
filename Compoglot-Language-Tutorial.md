# Basic Concepts

The compoglot language is build upon three different structures, the group, list and definition.  These structures may have a preceding name/identifier consisting of alphanumeric characters.

Structure Name | Example               | Contains                           | Notes
---------------|-----------------------|------------------------------------|-------
Groups         | `{ x y z }`           | Groups, lists or definitions, separated by whitespace | A group symbolizes a single object that is made up of multiple objects of **differing** types.
Lists          | `[ x , x ]`           | Groups, lists or definitions, separated by commas | A list symbolizes a single object that is made up of multiple objects of **the same** type

Definitions have an opening '(' and a closing ')'. A definition contains a comma separated list of parameters.