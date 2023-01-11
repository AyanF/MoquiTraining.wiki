### The Story

#### To Address
BSE AD Wakefit

#### Phonetics 
The first known phonetic studies were carried out as early as the 6th century BCE by Sanskrit grammarians.The scholar Pāṇini is among the most well known of these early investigators, whose grammar, written around 350 BCE, is influential in modern linguistics and still represents "the most complete generative grammar of any language yet written". His grammar formed the basis of modern linguistics and described several important phonetic principles

The Sanskrit study of phonetics is called Shiksha, refer to [Taittiriya Upanishad](https://en.wikipedia.org/wiki/Taittiriya_Upanishad)

This early period of modern phonetics included the development of an influential phonetic alphabet based on articulatory positions by Alexander Melville Bell. Known as visible speech, it gained prominence as a tool in the oral education of deaf children

### Definition 
A phonetic algorithm is an [algorithm](https://en.wikipedia.org/wiki/Algorithm) for indexing of words by their pronunciation

### Problem Statement
Unable to find match of similar sounding word with different spellings.

### Origin
Soundex was developed by Robert C. Russell and Margaret King Odell and patented in 1918 and 1922. 

To use the census Soundex to locate information about a person, you must know his or her full name and the state or territory in which he or she lived at the time of the census. It is also helpful to know the full name of the head of the household in which the person lived because census takers recorded information under that name.

The Soundex is a coded surname (last name) index based on the way a surname sounds rather than the way it is spelled. Surnames that sound the same, but are spelled differently, like SMITH and SMYTH, have the same code and are filed together. The soundex coding system was developed so that you can find a surname even though it may have been recorded under various spellings.

#### Working of Soundex 



Number | Represents the Letters
-- | --
1 | B, F, P, V
2 | C, G, J, K, Q, S, X, Z
3 | D, T
4 | L
5 | M, N
6 | R


Disregard the letters A, E, I, O, U, H, W, and Y.

Smith and Smythe = S530

### Types & Use Cases

- Cologne Phonetics - By Hans Postel in 1920's

> To enable indexing of German names

- New York State Identification and Intelligence System - 1970

> The New York State Identification and Intelligence System Phonetic Code, commonly known as NYSIIS, is a phonetic algorithm devised in 1970 as part of the New York State Identification and Intelligence System (now a part of the New York State Division of Criminal Justice Services). It features an accuracy increase of 2.7% over the traditional Soundex algorithm

- Matching Rating Approach - Western Airlines in 1977 

> The match rating approach (MRA) is a phonetic algorithm for indexing of words by their pronunciation developed by Western Airlines in 1977 for the indexation and comparison of [homophonous](https://en.wikipedia.org/wiki/Homophonous) names

*Encoding Rules*

> Delete all vowels unless the vowel begins the word

> Remove the second consonant of any double consonants present

> Reduce codex to 6 letters by joining the first 3 and last 3 letters only

*Comparing Rules*

> If the length difference between the encoded strings is 3 or greater, then no similarity comparison is done.

> Obtain the minimum rating value by calculating the length sum of the encoded strings and using table A

> Process the encoded strings from left to right and remove any identical characters found from both strings respectively.

> Process the unmatched characters from right to left and remove any identical characters found from both names respectively.

> Subtract the number of unmatched characters from 6 in the longer string. This is the similarity rating.

> If the similarity rating equal to or greater than the minimum rating then the match is considered good.


First encodes then compares 

- Daitch–Mokotoff Soundex - 1985 by Jewish genealogists Gary Mokotoff and Randy Daitch

In 1985, this author indexed the names of some 28,000 persons who legally changed their names while living in Palestine from 1921 to 1948, most of whom were Jews with Germanic or Slavic surnames. It was obvious there were numerous spelling variants of the same basic surname and the list should be soundexed. Using the conventional U.S. government system, which is based on the Russell system, many Eastern European Jewish names which sound the same did not soundex the same. The most prevalent were those names spelled interchangeably with the letter w or v,for example, the names Moskowitz and Moskovitz.

> Information is coded to the first six meaningful letters rather than four.

> The initial letter is coded rather than kept as is.

> Where two consecutive letters have a single sound, they are coded as a single number.

> When a letter or combination of letters may have two different sounds, it is double coded under the two different codes.

> A letter or combination of letters maps into ten possible codes rather than seven.


- Metaphone & Double Metaphone -  published by Lawrence Philips in 1990

> Published Metaphone in Computer Language magazine in 1990, as a replacement for Soundex. He coded in many common rules of English pronounciation that Soundex doesn't cover, such as when ‘C' is pronounced as ‘S' and when it is pronounced as ‘K. ex celery, cat, 

> Double Metaphone - French Names





- Caverphone David Hood in 2002

> The Caverphone was created by David Hood in the [Caversham Project](https://en.wikipedia.org/wiki/Caversham_Project) at the [University of Otago](https://en.wikipedia.org/wiki/University_of_Otago) in [New Zealand](https://en.wikipedia.org/wiki/New_Zealand) in 2002, revised in 2004. It was created to assist in data matching between late 19th century and early 20th century electoral rolls, where the name only needed to be in a "commonly recognisable form"

### Applications
- Spell Check
- Search 

### Constraints

Based on different types

### Outcome 

Able to store, match and index search.