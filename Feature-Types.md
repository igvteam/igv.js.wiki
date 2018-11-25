
## Track type = 'seg'  (segmented copy number)

```json
{
   "chr": string,
   "start": number,
   "end":   number,
   "value": number,
   "sampleId": string,
   "sampleKey": string
}
```
## Track type = 'annotation'
```json
{
   "chr": string,
   "start": number,
   "end":   number,
   "name": string,
   "color": string
}
```
## Track type = 'wig'
```json
{
   "chr": string,
   "start": number,
   "end":   number,
   "value": number,
   "color": string
}
```

## Track type = 'alignment'

### alignment
```
fields:

readName
chr 
start
strand
mq
lengthOnRef
fragmentLength
seq = seq;
qual = qualArray;
pairOrientation
tagDict
blocks = blocks.blocks;
insertions = blocks.insertions;

functions:

isMapped
isPaired
isProperPair
isFirstOfPair
isSecondOfPair
isSecondary
isSupplementary
isFailsVendorQualityCheck
isDuplicate
isMateMapped
mateStrand
tags 
```

### block / insertion
```
start = b.start;
len = b.len;
seq = b.seq;
qual = b.qual;
gapType = b.gapType;
```