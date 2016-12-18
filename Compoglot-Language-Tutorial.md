# Introduction

In language, often there are words that are spelt the same and yet have subtly different meanings. For instance, in the phrase `I drank water from my glass`, "glass" refers to the rounded cup used for drinking out of. On the other hand, in the phrase `My windows are made of glass`, the word "glass" refers to the transparent substance that commonly used to make windows. These subtly different but look-alike words are one of the sources of error in tools like Google translate. By specifying which meaning of the word `glass` you chose, Compoglot can generate translations far better than it would be able to by attempting to guess the meaning.

# Basics

## Empty Sentences
The smallest possible segment of compoglot is ```{}```. This code basically creates a new sentence, and all the code for that sentence should be contained within the braces. You may expect this to simply create an empty string, however (for most languages) this is not the case. Instead, since sentences in many languages finish their sentences with a period / decimal point / full stop, this will be outputted, to signify that the sentence you have created has finished. To test this in a terminal, use the following:

```
> compoglot cmd en "{}"
.
```

