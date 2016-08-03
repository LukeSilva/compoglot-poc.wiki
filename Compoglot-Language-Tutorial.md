# Concepts

The compoglot language is build upon three different structures, the group, list and definition.  These structures may have a preceding name/identifier consisting of alphanumeric characters.

The root node of a sentence definition in compoglot is a group, without a preceding name. The smallest valid compoglot code is therefore `{}`

Structure Name | Example               | Contains                           | Notes
---------------|-----------------------|------------------------------------|-------
Groups         | `group{ x y z }`        | Groups, lists or definitions, separated by whitespace | A group symbolizes a single object that is made up of multiple objects of **differing** types.
Lists          | `list[ x , x ]`         | Groups, lists or definitions, separated by commas | A list symbolizes a single object that is made up of multiple objects of **the same** type
Definitions    | `def(1,true,optional=7)`| Required parameters, and optional keyworded parameters, separated by commas | The basic element, which creates an object.

### Primitives
Compoglot supports integers, strings and booleans. 

Booleans can be constructed with `true` and `false ` or `T` and `F` as short hands.  

Strings may use either single or double quotes. No escaping is currently implemented for special characters.

### Naming
Many constructs in compoglot have two names. One longer and more descriptive, and one shorter, but less descriptive.

Longer names have capitalisation for every word. Eg: `SentenceType`

Shorter names are entirely lowercase Eg: `st`
