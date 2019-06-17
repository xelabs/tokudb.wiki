Welcome to the tokudb wiki!   
The fork is based on Percona Server 5.7 with many new features, includes:
* [feature] Built in jemalloc by default [#8e576b1](https://github.com/BohuTANG/tokudb/commit/8e576b1b670c7a0c72016af7d811f54a2dfe1cf2) [**DONE**]
* [feature] Built in TokuDB storage engine by default [#e6b2987](https://github.com/BohuTANG/tokudb/commit/e6b298791ff71149801b2c3d262ae9c87a87fe56) [**DONE**]
* [feature] Add TokuDB row operations to measure the performance [#1](https://github.com/BohuTANG/tokudb/issues/1) [**DONE**]
* [feature] Support TokuDB in Percona XtraBackup [**DONE**]
* [feature] Add zstd compression algorithm as default row_format [#2](https://github.com/BohuTANG/tokudb/issues/2) [**DONE**]
* [performace] Avoid fsync when binlog_group_commit is true [#58e61b8](https://github.com/BohuTANG/tokudb/commit/58e61b8aaf9c5cc4d1c5fceda475afde661280e8) [**DONE**]
* [bugfix] fixup 'ALTER TABLE ADD COLUMN DATE TIME DEFAULT CURRENT_TIMESTAMP' default value null [#d4953aa](https://github.com/XeLabs/tokudb/commit/d4953aa7f97fd985c6cd9e7935e9f5a818a292ff) [**DONE**]
* [bugfix] tokudb: support xa interleaving on slave thread [#1033c6a](https://github.com/XeLabs/tokudb/commit/1033c6ae36db712713aa7b8f4256267dba1446ed) [**DONE**]
* [feature] tokudb_cache_size configuration can be set dynamically [**TODO**]
* [feature] Import/Export TokuDB tablespace [**TODO**]
* [feature/bug/performance] Let me know...