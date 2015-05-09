Benchmark 

## result
Test in on my MacBook Pro
```
Cassandra:    Keyspace1
Date:       Sat May 09 00:05:47 PDT 2015
Keys:       16 bytes each
Values:     100 bytes each (50 bytes after compression)
Entries:    10000000
RawSize:    1106.3 MB (estimated)
FileSize:   629.4 MB (estimated)
WARNING: Assertions are enabled; benchmarks unnecessarily slow
------------------------------------------------
WARN  07:05:47 JNA link failure, one or more native method will be unavailable.
fillseq      :     9.11093 micros/op;   12.1 MB/s
readrandom   :    53.79030 micros/op; 

```

## Hotspot on read path


```
	at org.xerial.snappy.SnappyNative.rawUncompress(Native Method)
	at org.xerial.snappy.Snappy.rawUncompress(Snappy.java:395)
	at org.apache.cassandra.io.compress.SnappyCompressor.uncompress(SnappyCompressor.java:96)
	at org.apache.cassandra.io.compress.CompressedRandomAccessReader.decompressChunk(CompressedRandomAccessReader.java:119)
	at org.apache.cassandra.io.compress.CompressedRandomAccessReader.reBuffer(CompressedRandomAccessReader.java:88)
	at org.apache.cassandra.io.util.RandomAccessReader.seek(RandomAccessReader.java:283)
	at org.apache.cassandra.io.util.PoolingSegmentedFile.getSegment(PoolingSegmentedFile.java:42)
	at org.apache.cassandra.io.sstable.SSTableReader.getFileDataInput(SSTableReader.java:1645)
	at org.apache.cassandra.db.columniterator.SimpleSliceReader.<init>(SimpleSliceReader.java:57)
	at org.apache.cassandra.db.columniterator.SSTableSliceIterator.createReader(SSTableSliceIterator.java:65)
	at org.apache.cassandra.db.columniterator.SSTableSliceIterator.<init>(SSTableSliceIterator.java:42)
	at org.apache.cassandra.db.filter.SliceQueryFilter.getSSTableColumnIterator(SliceQueryFilter.java:185)
	at org.apache.cassandra.db.filter.QueryFilter.getSSTableColumnIterator(QueryFilter.java:62)
	at org.apache.cassandra.db.CollationController.collectAllData(CollationController.java:273)
	at org.apache.cassandra.db.CollationController.getTopLevelColumns(CollationController.java:62)
	at org.apache.cassandra.db.ColumnFamilyStore.getTopLevelColumns(ColumnFamilyStore.java:1915)
	at org.apache.cassandra.db.ColumnFamilyStore.getColumnFamily(ColumnFamilyStore.java:1748)
	at me.tango.cassandra.bench.CassandraBenchmark.readRandom(CassandraBenchmark.java:405)
	at me.tango.cassandra.bench.CassandraBenchmark.run(CassandraBenchmark.java:141)
	at me.tango.cassandra.bench.CassandraBenchmark.main(CassandraBenchmark.java:575)
```