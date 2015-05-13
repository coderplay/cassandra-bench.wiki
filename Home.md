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
By default the chunk size is 64kb. Every random seek should decompress at least 64KB data to get the result. In LevelDB, the size is 4KB. We can adjust the chunk size to 4KB.

    Map<String, String> compressionOptions = new HashMap<String, String>();
    compressionOptions.put("chunk_length_kb", "4");

We can see an throughput improvement after the config

```
Cassandra:    Keyspace1
Date:       Tue May 12 01:29:52 PDT 2015
Keys:       16 bytes each
Values:     100 bytes each (50 bytes after compression)
Entries:    10000000
RawSize:    1106.3 MB (estimated)
FileSize:   629.4 MB (estimated)
WARNING: Assertions are enabled; benchmarks unnecessarily slow
------------------------------------------------
WARN  08:29:52 JNA link failure, one or more native method will be unavailable.
fillseq      :     8.85510 micros/op;   12.5 MB/s
readrandom   :    19.16877 micros/op; 
```

## Second hotspot
```
	at java.util.concurrent.ConcurrentSkipListMap.findPredecessor(ConcurrentSkipListMap.java:691)
	at java.util.concurrent.ConcurrentSkipListMap.doGet(ConcurrentSkipListMap.java:781)
	at java.util.concurrent.ConcurrentSkipListMap.get(ConcurrentSkipListMap.java:1546)
	at org.apache.cassandra.db.Memtable.getColumnFamily(Memtable.java:286)
	at org.apache.cassandra.db.CollationController.collectAllData(CollationController.java:214)
	at org.apache.cassandra.db.CollationController.getTopLevelColumns(CollationController.java:62)
	at org.apache.cassandra.db.ColumnFamilyStore.getTopLevelColumns(ColumnFamilyStore.java:1915)
	at org.apache.cassandra.db.ColumnFamilyStore.getColumnFamily(ColumnFamilyStore.java:1748)
	at me.tango.cassandra.bench.CassandraBenchmark.readRandom(CassandraBenchmark.java:405)
	at me.tango.cassandra.bench.CassandraBenchmark.run(CassandraBenchmark.java:141)
	at me.tango.cassandra.bench.CassandraBenchmark.main(CassandraBenchmark.java:574)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:483)
	at com.intellij.rt.execution.application.AppMain.main(AppMain.java:134)
```

There are about 1M of <rowkey, columnfamily> entries in the memtable, while in leveldb, this number is less than 10K.  Quite a large number of entries caused low throughput memtable.  The memtable size can be adjusted by cassandra.yaml
```yaml
memtable_offheap_space_in_mb: 4
memtable_allocation_type: offheap_buffers
```


