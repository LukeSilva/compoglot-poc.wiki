# Introduction

In language, often there are words that are spelt the same and yet have subtly different meanings. For instance, in the phrase `I drank water from my glass`, "glass" refers to the rounded cup used for drinking out of. On the other hand, in the phrase `My windows are made of glass`, the word "glass" refers to the transparent substance that commonly used to make windows. These subtly different but look-alike words are one of the sources of error in tools like Google translate. By specifying which meaning of the word `glass` you chose, Compoglot can generate translations far better than it would be able to by attempting to guess the meaning.

## Specifications

Compoglot gives every meaning of a word a unique ID. You can retrieve the actual word for a given ID by writing `Noun(23)` for getting the noun with the ID of 23. Each of these must be comma separated inside a pair of braces to group words belonging to a sentence: `{ Noun(12), Noun(131), Noun(52) }`. This would create a sentence (technically a fragment) containing 3 different nouns.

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

# Construct Documentation

## Noun | n (ID,Article Type,Plural) - Definition
Defines a noun object

###Required Parameters:
* int **ID**: The identifier number for the noun. Can be found in the Noun list for your native language.
* int **Article**: The identifier number for the article / possessive pronoun that precedes the noun. See the table below:

 ID | Article 
----|---------
 -2 | a / an  
 -1 | the  
  0 | 
  1 | my
  2 | your (singular & potentially informal)
  3 | his
  4 | her
  5 | its
  6 | our
  7 | your (plural)
  8 | their
  9 | your (formal)
 10 | a lot of 
 11 | this

* bool **Plural**: If true, the noun is made into it's plural form.

###Keyword arguments:

* int **Numeral | num**: The preceding numeral, displaying a count of a plural noun. 

    If negative, the appropriate negative marker is added to the noun. 

    If zero, the numeral is ignored. 
    Hence, this number should be one *greater* than the number you wish to display. The value of zero is ignored, the value of 1 produces 0, the value of 2 produces 1, etc.

* int **Preposition | prepos**: Adds a preposition to the noun by it's identifier.

    TODO: Create a list of prepositions by their identifier numbers.

* bool **Reflexive | reflex**: Ensures the reflexive form of a pronoun.

    Eg: him -> himself. her -> herself

* Group **GenitiveNoun | genitive**: Adds a noun which this noun possesses. Accepts a NounGroup

* Group **RelativeClause | rclause**: Adds a relative clause to the noun. Accepts a RootGroup

* bool **RelativeClauseEssential | rclauseessential**: Should be set to true if the relative clause for this noun is essential to the meaning of the sentence. 

    In English this determines whether the word "which"(non-essential) or "that"(essential) is used to mark a relative clause.

* int **RelativeClauseObj | rclauseobj**: Should be set to the number of the object that this noun should replace in the relative clause. Should be set to 0 if this noun should replace the subject of the relative clause.

### Examples:
```
n(167,0,F)                => air
Noun(167,0,F)             => air
n(167,-1,F)               => the air
n(3,0,F,reflex=T)         => he (subject) / himself (object)
n(157,-1,T,num=5)         => the four tests
```

## Adjective | adj (ID) - Definition
Defines an adjective

###Required arguments:

* int **ID**: The identifier number of the adjective to add

    TODO: Create a list of adjectives.

### Examples:
```
adj(23)                   => blue
Adjective(23)             => blue
```

## It | it (ID) - Definition
Creates the correct pronoun to represent an object. Usually 'it' in English, however will pick the correct genered pronoun in langauges with genders

### Required arguments:

* int **ID**: The identifier number of the noun to represent with a pronoun

### Examples:
```
it(167)                    => it (en)  |  sie (de)
it(156)                    => it (en)  |  er  (de)
