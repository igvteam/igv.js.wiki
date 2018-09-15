# Alignment filtering (todo)

Filter alignments based on sam flags, for example

Property | Description | Default
------- | ------------ | --------
vendorFailed | filter alignments marked as failing vendor quality checks (bit 0x200) |  true
duplicates | filter alignments marked as a duplicate (bit 0x400) | true 
secondary | filter alignments marked secondary (bit 0x100) | false
supplementary | filter alignments marked as supplmentary (bit 0x800) | false
mqThreshold | filter alignments with mapping quality < supplied value (a number) | 0
readgroups | array of read group names ('RG' tag).  If present filter alignments not matching this set |