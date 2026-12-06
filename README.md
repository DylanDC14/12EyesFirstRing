# First Ring 12-Eye End Portal Seed Lists (Java 1.9 - 1.17.1)

about 32-37 million new seeds per version found compared to the old lists

| versions | seeds |
|---|---|
| 1.9 - 1.12.2 | 72,910,196 |
| 1.13 - 1.13.2 | 73,978,397 |
| 1.14 - 1.15.2 | 74,695,401 |
| 1.16 - 1.16.5 | 75,658,962 |
| 1.17 - 1.17.1 | 75,876,558 |


These new lists searched 2877 offsets that would cover about 99.9999% of portal rooms.  
The old lists only searched the 760 rng offset, meaning they only covered 12 eyes where the portal room was the first piece of the stronghold in that chunk. this only accounted for about 55% of all first ring 12 eyes

however due to carvers and features being able to override and remove blocks from earlier stronghold pieces which messes up the rng, there's still a substantial amount of 12 eyes missed and a good amount of false positives.

for 1.9-1.12.2 only about 70% of 12 eyes are found and about 30% false positives.  
it's pretty bad cause back then mineshafts could also offset the stronghold rng  
for 1.13 - 1.17.1 it's about 90% of all first ring 12 eyes found and 10% false positives.

Download the lists in [Releases](../../releases).  
Seed file format:  
**Columns:** `seed startX startZ portalCenterX framesY portalCenterZ eyeChunkX eyeChunkZ rngOffset` (1.12 also has `spawnX spawnZ`)
