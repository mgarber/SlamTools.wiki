Welcome to the SlamTools wiki!

## Key functionality to add
* Handle ambiguous cases. For example when a read is mapped with a number of missmatches/indels that makes the assertion that it is converted less certain or when a read/read pair maps with similar likelihood to two different locations where and the match requires different bases to be converted ---> should create a third output alignment with such ambiguous cases
* Handle pairs: Current implementation is for single end reads. A query sorted alignment would make the current implementation relatively easy to adapt
* Provide some tools for obtaining basic stats 