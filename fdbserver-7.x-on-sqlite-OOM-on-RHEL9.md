Moving from OEL7 to RHEL9, after running for a number of hours (10+), resident memory (`RSS` in ps, and `RES` in top) would inexplicably start to rise for `fdbservers` on `sqlite` storage. Eventually, after an hour or so, we’d hit the `fdbserver` configured maximum memory limit and it would throw an OOM.

Undoing global `TransparentHugePages` (THP) stopped the OOMs. Instead of the RHEL9 default of 'always', we set it to 'madvise' so applications that could make use of THP still had access but THP was not default.

Disabling THP for databases is a [common recommendation](#disable) for various reasons; the phenomenon we observed most closely matched [Transparent Huge Pages and Alternative Memory Allocators: A Cautionary Tale](https://www.digitalocean.com/blog/transparent-huge-pages-and-alternative-memory-allocators)(`fdb` uses `jemalloc` since version 7.x). THP support in FDB is recognized as a [`TODO`](https://github.com/apple/foundationdb/pull/910/files).

See [How to use, monitor, and disable transparent hugepages in Red Hat Enterprise Linux 6 ,7 and 8?](https://access.redhat.com/solutions/46111?ref=silvermou.se) for how to dynamically or permanently disable THP.

## References

1. <a name="disable">[Disable Transparent HugePages](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/disabling-transparent-hugepages.html) when you run OracleDB, [Transparent Huge Pages: Why We Disable It for Databases | PingCAP](https://www.pingcap.com/blog/transparent-huge-pages-why-we-disable-it-for-databases/), [Settling the Myth of Transparent HugePages for Databases](https://www.percona.com/blog/settling-the-myth-of-transparent-hugepages-for-databases/)
1. This page was helpful: [Huge Pages are a Good Idea (evanjones.ca)](https://www.evanjones.ca/hugepages-are-a-good-idea.html).