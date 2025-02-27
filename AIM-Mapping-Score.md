## Summary
The `MappingScore` is calculated by comparing metadata points between the _target_ content and the _source_ content. Target content is the content that we want to match against a set of sources. The score goes from 0 to 100, 100 being total confidence in the mapping.
Each metadata point evaluation has a score weight set by us which is added to the total depending on the result.
The weights have been (and continue to be) adjusted aiming at an accurate assessment of the mapping confidence. The sum of all evaluation scores can actually be higher than 100 but the result is capped at 100. The value of an evaluation can be negative, meaning that the evaluation will decrease the mapping score and lower the level of confidence.

## Evaluations

These are the values currently being used:

```
Title: 20
 target title matches to one of source AKA title

Type: 15
 target type matches source

TypeShort: -10
 source type is short film

Year: 20
 target year match

YearNear: 10
 target year is close

YearFuture: -20
 source year is after current year

Directors: 25
 target director or (creator/writer for TV shows) matches

DirectorsFar: -10
 target director exists and is different from source director
Cast: 20
 target cast match

CastFar: -10
 target cast differs from source

Duration: 5
 runtime match

DurationFar: -5
 runtime differs greatly

Genres: 5
 genres match

Animation: 10
 both target and source are animated media
IsAdult: -20
 source is adult content

SimilarTitle: 10
 titles are similar (fuzzy string matching)

ExternalId: 40
 target includes an external ID reference to source
```