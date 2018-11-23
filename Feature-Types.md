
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
chr = chrNames[refID];
start = pos;
flags = flag;
strand = !(flag & READ_STRAND_FLAG);
readName = readName;
cigar = cigar;
lengthOnRef = lengthOnRef;
fragmentLength = tlen;
mq = mq;\                
seq = seq;
qual = qualArray;
pairOrientation
tagBA = new Uint8Array(ba.buffer.slice(p, blockEnd));  // decode these on demand
blocks = blocks.blocks;
insertions = blocks.insertions;
```

### block
```
start = b.start;
len = b.len;
seq = b.seq;
qual = b.qual;
gapType = b.gapType;
```