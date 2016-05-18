## What is Compoglot?
Compoglot allows developers to create sentences in a variety of different languages through the use of a programming language which restricts the user to a vocabulary and grammar that is common between the supported output languages.

Repeated use of compoglot allows developers to create localizations in without knowing the target language. As Compoglot's input language is restictive, explicit, and without ambiguities, the localizations created by Compoglot are generally quite accurate.


## What languages does compoglot support?
English, German and Esperanto


## Can I see an example?
`[coolas@CoolArch ~]$ compoglot cmd en "(sub(n(173,0,false,true,0,false,false,false)) Verb(1) obj(1(n(504,0,false,false,0,false,false,false))) )"
Apples are food.
[coolas@CoolArch ~]$ compoglot cmd de "(sub(n(173,0,false,true,0,false,false,false)) Verb(1) obj(1(n(504,0,false,false,0,false,false,false))) )"
Äpfel sind Essen.
[coolas@CoolArch ~]$ compoglot cmd eo "(sub(n(173,0,false,true,0,false,false,false)) Verb(1) obj(1(n(504,0,false,false,0,false,false,false))) )"
Pomoj estas manĝaĵo.
`