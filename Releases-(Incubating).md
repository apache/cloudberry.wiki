## 📝 Release Page for Apache Cloudberry (Incubating)

### 📌 Purpose

This page tracks the release history of Apache Cloudberry (Incubating). Each release entry is **only posted once the community vote has passed**, following ASF Incubator guidelines.

### 📦 Published Releases

> ⚠️ No official releases yet. Once voting passes, details will appear here.

---

## 🔜 Upcoming Release Candidate: 2.0.0 (Proposed)

* **Git Tag:** `2.0.0-incubating-rc1`
* **Date of Tag:** *Thu Jun 5 17:42:50 2025 -0700*
* **Vote Thread:** https://lists.apache.org/thread/o7ysvxjw2dxy7bvc6o4x25sy9tzv1975
* **Result:** *Pending*

### 🔄 Changelist (Proposed)

*This changelist is auto-generated from PR titles included in tag `2.0.0-incubating-rc1`:*

## What's Changed
* [Including complete snapshot message into SharedSnapshot](https://github.com/apache/cloudberry/pull/631) by @weinan003
* [Fix explain analyze](https://github.com/apache/cloudberry/pull/619) by @fanfuxiaoran
* [Turn off enable_incremental_sort by default](https://github.com/apache/cloudberry/pull/623) by @gfphoenix78
* [Support sreh in copy from parse stage](https://github.com/apache/cloudberry/pull/621) by @weinan003
* [Fix plpython3.11](https://github.com/apache/cloudberry/pull/624) by @gfphoenix78
* [Add Parallel ANTI join cases.](https://github.com/apache/cloudberry/pull/617) by @avamingli
* [Fix ExplainNode forgetting to set sname for node 'T_TupleSplit'](https://github.com/apache/cloudberry/pull/629) by @fanfuxiaoran
* [Replace usages of InterruptPending to the flag of query cancellation …](https://github.com/apache/cloudberry/pull/631) by @fanfuxiaoran
* [Fix explain analyze hang](https://github.com/apache/cloudberry/pull/622) by @fanfuxiaoran
* [Fix volatile EquivalenceClass has no sortref.](https://github.com/apache/cloudberry/pull/604) by @avamingli
* [Disable ssl tap test default.](https://github.com/apache/cloudberry/pull/637) by @zhangwenchao-123
* [Update distributedlog_test.c: fix typo.](https://github.com/apache/cloudberry/pull/639) by @reshke
* [Disable gpmapreduce regress test in gpcontrib.](https://github.com/apache/cloudberry/pull/632) by @zhangwenchao-123
* [Cherry-pick of f37f6ef26a190bf645f82e10b60e1580f1e5ac55](https://github.com/apache/cloudberry/pull/628) by @reshke
* [Update gpshrink: fix reference before assignment](https://github.com/apache/cloudberry/pull/636) by @reshke
* [[AQUMV] Make get_matview_query public to get view query.](https://github.com/apache/cloudberry/pull/638) by @avamingli
* [Fix test parallel_retrieve_cursor/explain](https://github.com/apache/cloudberry/pull/641) by @fanfuxiaoran
* [UFileClose needs a return value. ](https://github.com/apache/cloudberry/pull/640) by @gongxun0928
* [Expose two functions to convert string to varchar/bpchar](https://github.com/apache/cloudberry/pull/644) by @gfphoenix78
* [Cherry-pick: Fix CDatumSortedSet handling of empty arrays causing errors in ORCA](https://github.com/apache/cloudberry/pull/643) by @jiaqizho
* [Update appendonly_compaction.c, add helpfull debug via Debug_appendon…](https://github.com/apache/cloudberry/pull/654) by @reshke
* [Bring back enable_geqo definition for extension compatibility sake](https://github.com/apache/cloudberry/pull/652) by @reshke
* [Fix add or alter tag value to object will error out when tag's allowe…](https://github.com/apache/cloudberry/pull/642) by @zhangwenchao-123
* [[gpcontrib] wait for wal sync before gp_replica_check](https://github.com/apache/cloudberry/pull/655) by @yjhjstz
* [Cherry-pick VACUUM stats & Vacuum progress related commits.](https://github.com/apache/cloudberry/pull/611) by @reshke
* [Fix reference leak on AO/AOCS partition tables with unique index.](https://github.com/apache/cloudberry/pull/649) by @avamingli
* [Refactor parallel scan node and framework](https://github.com/apache/cloudberry/pull/647) by @yjhjstz
* [Fix compile errors that has unused arguments or variables](https://github.com/apache/cloudberry/pull/673) by @gfphoenix78
* [Parallel DEDUP_SEMI and DEDUP_SEMI_REVERSE Join.(A new approach to process Semi Join Query in Parallel of MPP)](https://github.com/apache/cloudberry/pull/653) by @avamingli
* [Implement 3-phase aggregation with DEDUP HashAgg for DISTINCT.](https://github.com/apache/cloudberry/pull/676) by @avamingli
* [Cherry pick some bugfix PRs from gpdb](https://github.com/apache/cloudberry/pull/663) by @roseduan
* [Get back gp_distinct_plans tests.](https://github.com/apache/cloudberry/pull/680) by @avamingli
* [Suppress compiler warnings in release build.](https://github.com/apache/cloudberry/pull/674) by @reshke
* [fix incorrect first Tid during index scan which using bitmap index](https://github.com/apache/cloudberry/pull/679) by @gongxun0928
* [Load the IPC implement in interconnect dynamically.](https://github.com/apache/cloudberry/pull/646) by @zhangyue-hashdata
* [Fix explain analyze printing "never executed" uncorrectly](https://github.com/apache/cloudberry/pull/672) by @fanfuxiaoran
* [gpexpand: TRUNCATE coordinator-only tables for cleanup](https://github.com/apache/cloudberry/pull/666) by @x4m
* [Fast path to REFRESH materialized view.](https://github.com/apache/cloudberry/pull/682) by @avamingli
* [Cherry pick gporca commits Feb152022-Mar252022](https://github.com/apache/cloudberry/pull/678) by @leborchuk
* [Cherry-pick commits from GPDB](https://github.com/apache/cloudberry/pull/687) by @gfphoenix78
* [Cherry-pick ORCA InPlaceUpdate implementation](https://github.com/apache/cloudberry/pull/603) by @foreyes
* [Fix task timezone](https://github.com/apache/cloudberry/pull/684) by @roseduan
* [Cherry-pick orca and gpopt commits till 16Jun2022](https://github.com/apache/cloudberry/pull/688) by @leborchuk
* [Enhace tab completion for partition cmds](https://github.com/apache/cloudberry/pull/692) by @reshke
* [Use interface for storage interactions in Appendonly TAM](https://github.com/apache/cloudberry/pull/650) by @reshke
* [feat: Add .asf.yaml for Apache infrastructure integration](https://github.com/apache/cloudberry/pull/713) by @edespino
* [ci: add core Apache Cloudberry (incubating) build and test workflow](https://github.com/apache/cloudberry/pull/714) by @edespino
* [Remove DockerHub auth from workflow](https://github.com/apache/cloudberry/pull/719) by @edespino
* [Use BIO_{get,set}_app_data instead of BIO_{get,set}_data.](https://github.com/apache/cloudberry/pull/716) by @zhangwenchao-123
* [Make gp-style partition table compatible with greenplum](https://github.com/apache/cloudberry/pull/695) by @gfphoenix78
* [[skip ci] Doc: fix org change that link dead for discuss](https://github.com/apache/cloudberry/pull/707) by @yihong0618
* [ci: Re-enable tests with increased shared memory](https://github.com/apache/cloudberry/pull/727) by @edespino
* [Use nfd.revents to indicates which event(s) may occur or have occurred.](https://github.com/apache/cloudberry/pull/710) by @zhangyue-hashdata
* [Doc: update basic community files for ASF](https://github.com/apache/cloudberry/pull/696) by @tuhaihe
* [[skip ci] Doc: update the Apache Security email address](https://github.com/apache/cloudberry/pull/730) by @tuhaihe
* [Cherry-pick gporca commits to fix Bug 669 ](https://github.com/apache/cloudberry/pull/708) by @leborchuk
* [Fix test cases for gp-style partition in single-node mode](https://github.com/apache/cloudberry/pull/736) by @gfphoenix78
* [Fix directory table ci test unstable.](https://github.com/apache/cloudberry/pull/733) by @zhangwenchao-123
* [Fix compile error when disable-faultinjector](https://github.com/apache/cloudberry/pull/660) by @roseduan
* [Fix REFRESH fast path.](https://github.com/apache/cloudberry/pull/720) by @avamingli
* [Fix maybe uniniatilzed access of variable](https://github.com/apache/cloudberry/pull/709) by @reshke
* [Adding additional test suite.](https://github.com/apache/cloudberry/pull/735) by @edespino
* [Fix unrecognized node type of pg_task](https://github.com/apache/cloudberry/pull/744) by @roseduan
* [Optimize DISTINCT, ORDER BY and DISTINCT ON when Aggregation without Group By.](https://github.com/apache/cloudberry/pull/685) by @avamingli
* [ci: add PR edit trigger and improve CI skip instructions [skip ci]](https://github.com/apache/cloudberry/pull/751) by @edespino
* [Throws ERROR when statement_mem is set to greater than max_statement_…](https://github.com/apache/cloudberry/pull/752) by @roseduan
* [[AQUMV]Enable answer query using Materialized View for external table.](https://github.com/apache/cloudberry/pull/702) by @avamingli
* [Update Greetings Workflow for Apache Cloudberry (Incubating)](https://github.com/apache/cloudberry/pull/754) by @edespino
* [ORCA: Fix eliminate self comparison](https://github.com/apache/cloudberry/pull/722) by @fanfuxiaoran
* [Make gp_matview_aux and gp_matview_tables unshared catalog.](https://github.com/apache/cloudberry/pull/756) by @avamingli
* [Ignore temp files.](https://github.com/apache/cloudberry/pull/755) by @avamingli
* [[Feature] Dynamic Table.](https://github.com/apache/cloudberry/pull/725) by @avamingli
* [fix: cherry-pick better local dev for ssh from gpdb close #746](https://github.com/apache/cloudberry/pull/747) by @yihong0618
* [Cherry-pick fix coredum when use group by with jit enabled](https://github.com/apache/cloudberry/pull/760) by @yjhjstz
* [Fix type error of PG_PASSWORD_HISTORY_H macro.](https://github.com/apache/cloudberry/pull/762) by @zhangwenchao-123
* [[AQUMV] Answer Aggregation Query Directly.](https://github.com/apache/cloudberry/pull/705) by @avamingli
* [Fix some compilation and habitual thinking errors.](https://github.com/apache/cloudberry/pull/767) by @zhangwenchao-123
* [test: support multiple make targets in single matrix entry](https://github.com/apache/cloudberry/pull/766) by @edespino
* [Restore removal of unused directory](https://github.com/apache/cloudberry/pull/773) by @edespino
* [Format taskcmds.c to follow PostgreSQL coding style.](https://github.com/apache/cloudberry/pull/775) by @avamingli
* [Add pg_dynamic_tables system view.](https://github.com/apache/cloudberry/pull/771) by @avamingli
* [Fix error message for unexisted tag](https://github.com/apache/cloudberry/pull/779) by @reshke
* [Cherry-Pick  Fix potential nullptr dereference issue etc](https://github.com/apache/cloudberry/pull/777) by @yjhjstz
* [[skip ci] Doc: update the SECURITY.md](https://github.com/apache/cloudberry/pull/770) by @tuhaihe
* [Allow using table access method when creating partition table](https://github.com/apache/cloudberry/pull/764) by @gfphoenix78
* [Open relation SMGR before use](https://github.com/apache/cloudberry/pull/785) by @reshke
* [Add EXTERNAL TABLE to autocomplete](https://github.com/apache/cloudberry/pull/774) by @hyongtao-db
* [Collect query info when 'ExecCheckXactReadOnly' reports error](https://github.com/apache/cloudberry/pull/769) by @fanfuxiaoran
* [support custom smgr for extension](https://github.com/apache/cloudberry/pull/763) by @gongxun0928
* [Cherry-pick Do not match non vars in inner plan's target for LASJ_NOTIN etc](https://github.com/apache/cloudberry/pull/772) by @yjhjstz
* [Enhance Dynamic Table auto-refresh task.](https://github.com/apache/cloudberry/pull/778) by @avamingli
* [ORCA: allow not enforce distribution key in 3-stage aggregate](https://github.com/apache/cloudberry/pull/776) by @jiaqizho
* [Cherry-Pick  Refactor setDistributedTransactionContext etc](https://github.com/apache/cloudberry/pull/788) by @yjhjstz
* [Revert: "Vacuum auxiliary TOAST should not be dispatched."  to eliminate flaky tests](https://github.com/apache/cloudberry/pull/794) by @gongxun0928
* [Enhance Build Pipeline with Debug and Core Analysis Support](https://github.com/apache/cloudberry/pull/784) by @edespino
* [Process 'T_CustomScanState' in ExecSquelchNode](https://github.com/apache/cloudberry/pull/768) by @fanfuxiaoran
* [Update branch check with current test job names [skip ci]](https://github.com/apache/cloudberry/pull/799) by @edespino
* [Add isolation2 and parallel-retrieve test matrix entries](https://github.com/apache/cloudberry/pull/801) by @edespino
* [Add test case with ORCA query optimizer enabled](https://github.com/apache/cloudberry/pull/800) by @edespino
* [[1/2] Cherry-Pick Harden dsm_impl.c against unexpected EEXIST etc](https://github.com/apache/cloudberry/pull/797) by @yjhjstz
* [[2/2] Cherry-pick ecpglib: call newlocale() once per process etc](https://github.com/apache/cloudberry/pull/802) by @yjhjstz
* [Add dynamic test selection and flexible defaults](https://github.com/apache/cloudberry/pull/805) by @edespino
* [Cherry pick Revert "Remove unused Dynamic (bitmap/index/table) Scan code"](https://github.com/apache/cloudberry/pull/796) by @jiaqizho
* [Maintain Data Status of Materialized Views for Partitioned Tables.](https://github.com/apache/cloudberry/pull/786) by @avamingli
* [Support multi stage hashagg for groupingsets with unsortable refs](https://github.com/apache/cloudberry/pull/810) by @avamingli
* [Cherry-Pick Escape database name for dbconn etc](https://github.com/apache/cloudberry/pull/809) by @yjhjstz
* [Add xmin, xmax in test cases for troubleshooting flakiness.](https://github.com/apache/cloudberry/pull/808) by @avamingli
* [[2/2]Cherry-Pick Fix gpcheckcat false alarms for pg_default_acl etc](https://github.com/apache/cloudberry/pull/814) by @yjhjstz
* [ci: Introduce installcheck-cbdb-parallel [skip ci]](https://github.com/apache/cloudberry/pull/819) by @edespino
* [Fix flake test bfv_meta_track](https://github.com/apache/cloudberry/pull/817) by @yjhjstz
* [Fix directory table problems and add guc allow_dml_directory_table.](https://github.com/apache/cloudberry/pull/683) by @zhangwenchao-123
* [Fix orca target list will be disordered when function's return_type i…](https://github.com/apache/cloudberry/pull/813) by @zhangwenchao-123
* [Removed transforming of hasharray to hashstring (#14121)](https://github.com/apache/cloudberry/pull/816) by @avamingli
* [Support ALTER TABLE SET DISTRIBUTED BY for external tables](https://github.com/apache/cloudberry/pull/818) by @avamingli
* [FIX: re-enable the NL-index in ORCA and fix the Join2IndexApplyGeneric](https://github.com/apache/cloudberry/pull/807) by @jiaqizho
* [Cherry pick "Derive Combined Hashed Spec For Outer Joins"](https://github.com/apache/cloudberry/pull/804) by @jiaqizho
* [Cherry-pick: Remove dead code MPool (#15511)](https://github.com/apache/cloudberry/pull/792) by @hyongtao-db
* [Don't simplify uncorrelated EXISTS sublink in some cases](https://github.com/apache/cloudberry/pull/823) by @avamingli
* [Fix crash that partition table has no encoding attributes for new col…](https://github.com/apache/cloudberry/pull/820) by @gfphoenix78
* [Clean some typos about IVM](https://github.com/apache/cloudberry/pull/825) by @hyongtao-db
* [CherryPick Resolve a FIXME in merge_leaf_stats() etc](https://github.com/apache/cloudberry/pull/827) by @yjhjstz
* [Enhance the code style of IVM](https://github.com/apache/cloudberry/pull/829) by @hyongtao-db
* [Cherrypick "Orca enable update and delete on partitioned tables (#14129)"](https://github.com/apache/cloudberry/pull/822) by @jiaqizho
* [Convert float8 with double instead of long double](https://github.com/apache/cloudberry/pull/826) by @avamingli
* [Cherry-pick: COPY FORM doesn't throw out ERROR: extra data after last expected column (7X) ](https://github.com/apache/cloudberry/pull/793) by @hyongtao-db
* [Cherry pick ORCA predicates subquery,CUBE result grouping set, multiple grouping set... ](https://github.com/apache/cloudberry/pull/830) by @jiaqizho
* [CherryPick ao/co index build scans: Only use SnapshotAny etc](https://github.com/apache/cloudberry/pull/832) by @yjhjstz
* [Support create directory table with location.](https://github.com/apache/cloudberry/pull/798) by @zhangwenchao-123
* [CI: run the parallel regression tests with a user-specified connections](https://github.com/apache/cloudberry/pull/835) by @yjhjstz
* [src/timezone/zic.c: handle strdup failure](https://github.com/apache/cloudberry/pull/836) by @chipitsine
* [Cherry pick Acquire sample rows for root partition to build extend statistics etc](https://github.com/apache/cloudberry/pull/828) by @Tao-Ma
* [Fix uninitialized value in segno calculation](https://github.com/apache/cloudberry/pull/831) by @avamingli
* [Cherrypick FIXME enable 64bit bitmapset and update visimap etc](https://github.com/apache/cloudberry/pull/843) by @yjhjstz
* [Fix possible inconsistency between bitmap LOV table and index](https://github.com/apache/cloudberry/pull/838) by @avamingli
* [Cherry pick Refactor SaveOidAssignments and RestoreOidAssignments logic etc.](https://github.com/apache/cloudberry/pull/844) by @Tao-Ma
* [Optimize code of IVM and fix some typos](https://github.com/apache/cloudberry/pull/833) by @hyongtao-db
* [Add hook functions for xlog, allow custom Table-AM to implement custom wal.](https://github.com/apache/cloudberry/pull/848) by @gongxun0928
* [Cherry pick Assign different Mdid types and some fixes](https://github.com/apache/cloudberry/pull/834) by @jiaqizho
* [CherryPick Fix ic_proxy compilation for when HOST_NAME_MAX is unavailable etc](https://github.com/apache/cloudberry/pull/847) by @yjhjstz
* [Make remapper->typmodmap alloc in remapper->mycontext.](https://github.com/apache/cloudberry/pull/851) by @yjhjstz
* [Remove gp_toolkit_test.sql](https://github.com/apache/cloudberry/pull/845) by @avamingli
* [Refactor internals to support pageinspect](https://github.com/apache/cloudberry/pull/850) by @reshke
* [cherry-pick Brin-related commits ](https://github.com/apache/cloudberry/pull/846) by @reshke
* [Fix colLargeRowIndexes array overflow](https://github.com/apache/cloudberry/pull/853) by @yjhjstz
* [Add system PATH to findCmdInPath (#15477)](https://github.com/apache/cloudberry/pull/852) by @avamingli
* [Cherry pick "orca support Foreign Scans"](https://github.com/apache/cloudberry/pull/839) by @jiaqizho
* [Rename database name in test_dbconn.py to avoid mismatching](https://github.com/apache/cloudberry/pull/857) by @avamingli
* [FIX: cherry-pick missing icw test cases](https://github.com/apache/cloudberry/pull/863) by @jiaqizho
* [CherryPick Fix flaky idle_gang_cleaner case etc](https://github.com/apache/cloudberry/pull/856) by @yjhjstz
* [Cherry-pick: ALTER TABLE SET ACCESS METHOD support part 1](https://github.com/apache/cloudberry/pull/861) by @reshke
* [CherryPick Bump minimum requirement of zstd to 1.4.0 etc](https://github.com/apache/cloudberry/pull/864) by @yjhjstz
* [Refactor AO macro RelationIsAppendOptimized (#15546)](https://github.com/apache/cloudberry/pull/858) by @avamingli
* [Cherry-pick Allow role names started with 'gp_' and etc](https://github.com/apache/cloudberry/pull/860) by @Tao-Ma
* [Cherry Pick resqueue: Fix statement leak for holdable cursors etc](https://github.com/apache/cloudberry/pull/869) by @yjhjstz
* [Create Block Directory for Materialized Views of AO storage.](https://github.com/apache/cloudberry/pull/866) by @avamingli
* [Cherry pick Correct comment about relstats aggregation and relallivisible commit ac4c8a6a47 until 8ad51a0df3](https://github.com/apache/cloudberry/pull/870) by @MisterRaindrop
* [remove FIXME in function create_motion_path_for_updel (#15968)](https://github.com/apache/cloudberry/pull/867) by @avamingli
* [Cherry-pick Add gp_stat_progress_dtx_recovery for observability](https://github.com/apache/cloudberry/pull/872) by @yjhjstz
* [Cherry pick "ORCA support ext stats, Fix EPQ..."](https://github.com/apache/cloudberry/pull/855) by @jiaqizho
* [walrep: Use regular libpq protocol](https://github.com/apache/cloudberry/pull/874) by @avamingli
* [Prevent CREATE TABLE from using dangling tablespace](https://github.com/apache/cloudberry/pull/876) by @gfphoenix78
* [Cherry-pick Do not use immediate restart in regress test](https://github.com/apache/cloudberry/pull/878) by @yjhjstz
* [Update appendonlyblockdirectory.c: imporve coding style.](https://github.com/apache/cloudberry/pull/811) by @reshke
* [Fix pg_stat_statements node type unexpected warning (#15094)](https://github.com/apache/cloudberry/pull/880) by @avamingli
* [Cherry-pick series of AO options/AO relations related commits. ](https://github.com/apache/cloudberry/pull/871) by @reshke
* [[skip ci] Set `dismiss_stale_reviews: false` in .asf.yaml](https://github.com/apache/cloudberry/pull/879) by @tuhaihe
* [Cherry-pick "foreign partitions, HashIndexes and some fixes"](https://github.com/apache/cloudberry/pull/877) by @jiaqizho
* [Cherry Pick Fix orphaned temp namespace catalog entry left on coordinator](https://github.com/apache/cloudberry/pull/882) by @yjhjstz
* [fdw related commits cherry pick ](https://github.com/apache/cloudberry/pull/885) by @Mulily0513
* [Add caveat to popen_with_stderr](https://github.com/apache/cloudberry/pull/883) by @avamingli
* [Fix gp_toolkit.__gp_aocsseg_history crash on non-aocs tables.](https://github.com/apache/cloudberry/pull/888) by @avamingli
* [Cherry Pick fix gpload insert mode not included in transaction ](https://github.com/apache/cloudberry/pull/887) by @yjhjstz
* [Cherry-pick "Dynamic Partition Elimination, retrieving relation columns, update tests, intermedia agg"](https://github.com/apache/cloudberry/pull/881) by @jiaqizho
* [Ao set ao aoco-related cherry-picks ](https://github.com/apache/cloudberry/pull/886) by @reshke
* [Remove a fixme of plpgsql tests](https://github.com/apache/cloudberry/pull/890) by @avamingli
* [Fix potential use-after-free in error handling.](https://github.com/apache/cloudberry/pull/895) by @yjhjstz
* [Cherry Pick Don't emit critical error message when gppkg is missing etc](https://github.com/apache/cloudberry/pull/894) by @yjhjstz
* [Optimize MPP FDW LIMIT/OFFSET push down when there is NULL/0. (#17246)](https://github.com/apache/cloudberry/pull/896) by @avamingli
* [Ao related commits cherry-pick](https://github.com/apache/cloudberry/pull/884) by @reshke
* [Cherry-pick series of pg_upgrade related work. ](https://github.com/apache/cloudberry/pull/898) by @reshke
* [Fix incorrect codes in pg_backup_archiver.c](https://github.com/apache/cloudberry/pull/899) by @reshke
* [CherryPick Add warning and guard code for zero-column table etc](https://github.com/apache/cloudberry/pull/903) by @yjhjstz
* [Cherry pick "pushdown in union all, pruned partitions, plans with the ProjectSet node..."](https://github.com/apache/cloudberry/pull/905) by @jiaqizho
* [Fix partition creation to handle MAXVALUE in subpartition bounds](https://github.com/apache/cloudberry/pull/904) by @avamingli
* [Cherry Pick Dispatch ALTER DATABASE with options etc](https://github.com/apache/cloudberry/pull/906) by @yjhjstz
* [Cherry-pick  Make ALTER TABLE ... OWNER recurse by default  etc](https://github.com/apache/cloudberry/pull/907) by @yjhjstz
* [Cherry-pick series of BRIN + AO commits until 63d916b0c3](https://github.com/apache/cloudberry/pull/859) by @reshke
* [Fix wrong result due to ignore PlaceHolderVar.](https://github.com/apache/cloudberry/pull/911) by @tenderwg
* [Cherry-pick Resolve duplicate reloptions output in compresstype.source etc](https://github.com/apache/cloudberry/pull/910) by @yjhjstz
* [Get streaming hash aggregate back](https://github.com/apache/cloudberry/pull/913) by @avamingli
* [Cherry-Pick Fix possible inconsistency between bitmap LOV table and index etc](https://github.com/apache/cloudberry/pull/915) by @yjhjstz
* [Fix an "unexpected gang size" issue.](https://github.com/apache/cloudberry/pull/919) by @tenderwg
* [Cherry-Pick Resolve a FIXME in MergeAttributes() etc](https://github.com/apache/cloudberry/pull/921) by @yjhjstz
* [Cherry pick "index only scan, ao support index only scan..."](https://github.com/apache/cloudberry/pull/916) by @jiaqizho
* [Cherry-Pick Fix for supporting deferrable keyword on primary/unique keys ect](https://github.com/apache/cloudberry/pull/923) by @yjhjstz
* [[skip ci] [Cleanup 1] Doc: update the project name to Apache Cloudberry](https://github.com/apache/cloudberry/pull/925) by @tuhaihe
* [Fix the locus of foreign upper path (#15821)](https://github.com/apache/cloudberry/pull/931) by @avamingli
* [Cherry pick "CLogical[Dynamic]IndexOnlyGet, Hash subplans, Update Index Scan Costing..."](https://github.com/apache/cloudberry/pull/926) by @jiaqizho
* [Cherry-Pick Fix ANALYZE bug in expand_vacuum_rels etc](https://github.com/apache/cloudberry/pull/936) by @yjhjstz
* [CherryPick Add two macros RelationStorageIsAoRows|RelationStorageIsAoCols](https://github.com/apache/cloudberry/pull/943) by @yjhjstz
* [Add RPM to build step](https://github.com/apache/cloudberry/pull/942) by @leborchuk
* [Cherry-pick and refactor the extension pg_hint_plan](https://github.com/apache/cloudberry/pull/940) by @jiaqizho
* [Cherry-Pick Run REFRESH MATERIALIZED VIEW CONCURRENTLY in right security context etc](https://github.com/apache/cloudberry/pull/946) by @yjhjstz
* [Cherry pick "ORCA support hint plan, row security..."](https://github.com/apache/cloudberry/pull/944) by @jiaqizho
* [[skip ci] [Cleanup 7] Remove unused TEXT files from top directory](https://github.com/apache/cloudberry/pull/939) by @tuhaihe
* [Cherry-pick Fix a statement leak involving self-deadlocks](https://github.com/apache/cloudberry/pull/949) by @yjhjstz
* [[Cleanup 2] Update Cloudberry info in configuration files ](https://github.com/apache/cloudberry/pull/924) by @tuhaihe
* [[Cleanup 5] Update license headers for ASF rules](https://github.com/apache/cloudberry/pull/935) by @tuhaihe
* [Cherry-pick series of pg_upgrade work. ](https://github.com/apache/cloudberry/pull/955) by @reshke
* [Suppress unused function warn when configure with --disable-orca](https://github.com/apache/cloudberry/pull/951) by @reshke
* [CherryPick autostats: Use SKIP_LOCKED for ANALYZE](https://github.com/apache/cloudberry/pull/960) by @yjhjstz
* [Fix gp_hyperloglog cstring type hadnling](https://github.com/apache/cloudberry/pull/953) by @reshke
* [Cherry-Pick Use ERROR for dispatcher liveness checks etc](https://github.com/apache/cloudberry/pull/962) by @yjhjstz
* [Cherry-pick a few handy commits. ](https://github.com/apache/cloudberry/pull/957) by @reshke
* [Cherry-pick series of brin-related fixes](https://github.com/apache/cloudberry/pull/912) by @reshke
* [Revert "Fix crashes of lateral join (#16958)"](https://github.com/apache/cloudberry/pull/966) by @yjhjstz
* [Cherry pick "table aliases in ORCA, Support Query Parameters, join order hints"](https://github.com/apache/cloudberry/pull/959) by @jiaqizho
* [Add help information for gpfdist](https://github.com/apache/cloudberry/pull/972) by @yjhjstz
* [More brin-related cherry-pick fixes and cherry-picks](https://github.com/apache/cloudberry/pull/970) by @reshke
* [Cherry-pick pg upgrade work ](https://github.com/apache/cloudberry/pull/964) by @reshke
* [Cherry-Pick Lock leaf partitions for Insert Statement when GDD disabled](https://github.com/apache/cloudberry/pull/971) by @yjhjstz
* [Fix pgcrypto to support OpenSSL >= 3.0.0](https://github.com/apache/cloudberry/pull/973) by @yjhjstz
* [Pass relation Oid to smgr_AORelOpenSegFile.](https://github.com/apache/cloudberry/pull/956) by @reshke
* [Cherry-Pick pgcrypto upgrade related ](https://github.com/apache/cloudberry/pull/975) by @yjhjstz
* [[ORCA] Fix ORCA unit-tests](https://github.com/apache/cloudberry/pull/976) by @jiaqizho
* [New series of ao/co - related cherry-picks ](https://github.com/apache/cloudberry/pull/897) by @reshke
* [Fix crash that syslog receives messages from threads](https://github.com/apache/cloudberry/pull/977) by @gfphoenix78
* [[ORCA] Add the `ErelstoragePAX` in ORCA](https://github.com/apache/cloudberry/pull/979) by @jiaqizho
* [Cherry pick postgresql CVE-2025-1094](https://github.com/apache/cloudberry/pull/980) by @Tao-Ma
* [Update Makefile: fix typo. s/appendonly/aocs/](https://github.com/apache/cloudberry/pull/981) by @reshke
* [[Cleanup 4] Remove concourse and hd-ci related files](https://github.com/apache/cloudberry/pull/920) by @tuhaihe
* [[Cleanup 3] Epic: Rebrand Names and URLs for ASF Compliance](https://github.com/apache/cloudberry/pull/731) by @tuhaihe
* [Cherry-pick pg_upgrade work](https://github.com/apache/cloudberry/pull/985) by @reshke
* [[AQUMV] Extend AQUMV to support materialized views on partitioned tables.](https://github.com/apache/cloudberry/pull/965) by @avamingli
* [Fix volatile qualifier discard and ensure safe access to PGPROC in lock](https://github.com/apache/cloudberry/pull/963) by @yjhjstz
* [Fix FIPS mode checks and initialize segfile_count](https://github.com/apache/cloudberry/pull/986) by @yjhjstz
* [Fix gpcheckcat that checks foreign key reference for appendonly tables](https://github.com/apache/cloudberry/pull/988) by @gfphoenix78
* [remove deprecated warning log, ao/aocs has support DynamicIndexOnlyScan](https://github.com/apache/cloudberry/pull/994) by @gongxun0928
* [Fix wrong join_rel size estimates for anti join.](https://github.com/apache/cloudberry/pull/934) by @tenderwg
* [CI: enable daily coverity scan](https://github.com/apache/cloudberry/pull/849) by @chipitsine
* [CI: coverity scan: do not build in parallel](https://github.com/apache/cloudberry/pull/998) by @chipitsine
* [[skip ci] Add Coverity Scan Badge](https://github.com/apache/cloudberry/pull/993) by @tuhaihe
* [CI: Refactor Coverity scan workflow](https://github.com/apache/cloudberry/pull/1000) by @tuhaihe
* [Cherry-pick Reuse the epoll object to fix the dispatcher performance](https://github.com/apache/cloudberry/pull/997) by @yjhjstz
* [[Cleanup 6] Doc: update the NOTICE and LICENSE files](https://github.com/apache/cloudberry/pull/812) by @tuhaihe
* [Optimize AOCS scan performance by introducing specialized no-qual path ](https://github.com/apache/cloudberry/pull/1010) by @yjhjstz
* [[skip ci] Add .DS_Store to .gitignore](https://github.com/apache/cloudberry/pull/1006) by @tuhaihe
* [Remove the HTBL in motion](https://github.com/apache/cloudberry/pull/1012) by @jiaqizho
* [Cherry-pick hardcode the attributes of GpSegmentId in GetContentIdsFromPlanForSin…](https://github.com/apache/cloudberry/pull/1019) by @HuSen8891
* [Revert "Prepare GUC option string only once during gang creation"](https://github.com/apache/cloudberry/pull/1017) by @HuSen8891
* [Fix always rebuild gang when cdbdisp_dispatchCommandInternal.](https://github.com/apache/cloudberry/pull/995) by @zhangwenchao-123
* [Revert "Include distributed xid in transaction commit WAL in all cases"](https://github.com/apache/cloudberry/pull/1018) by @HuSen8891
* [Push the runtime filter from HashJoin down to SeqScan.](https://github.com/apache/cloudberry/pull/724) by @zhangyue-hashdata
* [revert 'extend relfilenode from 32 bit(Oid) to 64 bit(RelFileNodeId)'](https://github.com/apache/cloudberry/pull/1023) by @HuSen8891
* [Fix: Cleanup tables which has self define table access method.](https://github.com/apache/cloudberry/pull/1026) by @yjhjstz
* [Add CommandId to XLOG if serverless mode is enabled](https://github.com/apache/cloudberry/pull/1021) by @HuSen8891
* [Add optional support for CLOCK_MONOTONIC_COARSE when explain analyze](https://github.com/apache/cloudberry/pull/1011) by @yjhjstz
* [Improve appendonly_getnextslot to optimize tuple retrieval](https://github.com/apache/cloudberry/pull/1025) by @yjhjstz
* [Temp ignore refresh_compare test](https://github.com/apache/cloudberry/pull/1015) by @yjhjstz
* [CI: upload Cloudberry debuginfo RPM build artifacts](https://github.com/apache/cloudberry/pull/1016) by @yjhjstz
* [[ORCA] Simply some logic of code](https://github.com/apache/cloudberry/pull/1013) by @jiaqizho
* [Add quick path to exit GpDestroyParallelDSMEntry.](https://github.com/apache/cloudberry/pull/1020) by @HuSen8891
* [[ORCA] Remove the IntoClause related logic in the CTAS](https://github.com/apache/cloudberry/pull/978) by @jiaqizho
* [Fix potential overflow in binary search mid calculation](https://github.com/apache/cloudberry/pull/1028) by @yjhjstz
* [Adjust the loading order of preload](https://github.com/apache/cloudberry/pull/1027) by @MisterRaindrop
* [check whether attr_encodings is null when call AddRelationAttributeEncodings](https://github.com/apache/cloudberry/pull/1001) by @gongxun0928
* [Optimize MV invalidation overhead using reference counting.](https://github.com/apache/cloudberry/pull/1029) by @avamingli
* [Do not disable the locking optimization for single node](https://github.com/apache/cloudberry/pull/1033) by @HuSen8891
* [[skip ci] Enable GitHub Wiki for Cloudberry via .asf.yaml](https://github.com/apache/cloudberry/pull/1034) by @tuhaihe
* [Update GitHub CI contexts in .asf.yaml (#1035) [skip ci]](https://github.com/apache/cloudberry/pull/1038) by @edespino
* [Cleanup: remove old brand name in files](https://github.com/apache/cloudberry/pull/1030) by @tuhaihe
* [Enable GitHub Discussions for Cloudberry](https://github.com/apache/cloudberry/pull/1039) by @tuhaihe
* [Optimize Materialized View Status Maintenance for Partitioned Tables](https://github.com/apache/cloudberry/pull/990) by @avamingli
* [Update indexscan.c: s/XMIN_COMITTTED/XMIN_COMMITTED](https://github.com/apache/cloudberry/pull/1040) by @reshke
* [Optimize lock for select-for-update and similar queries](https://github.com/apache/cloudberry/pull/1047) by @HuSen8891
* [Feature: introduce a high-performance hybrid row-columnar storage engine (1/4)](https://github.com/apache/cloudberry/pull/1041) by @jiaqizho
* [Feature: introduce a high-performance hybrid row-columnar storage engine (2/4)](https://github.com/apache/cloudberry/pull/1042) by @jiaqizho
* [Feature: introduce a high-performance hybrid row-columnar storage engine (3/4)](https://github.com/apache/cloudberry/pull/1043) by @jiaqizho
* [Feature: introduce a high-performance hybrid row-columnar storage engine (4/4)](https://github.com/apache/cloudberry/pull/1044) by @jiaqizho
* [Fix activeTaskCount increment for CRON_TASK_WAITING tasks](https://github.com/apache/cloudberry/pull/1037) by @yjhjstz
* [CI: Enable PAX module in Coverity scan workflow](https://github.com/apache/cloudberry/pull/1050) by @tuhaihe
* [LICENSE: add licenses for bundled python packages](https://github.com/apache/cloudberry/pull/1053) by @tuhaihe
* [Add SonarQube for Apache Cloudberry](https://github.com/apache/cloudberry/pull/1004) by @tuhaihe
* [Show pax relation relfilenode in pg_waldump](https://github.com/apache/cloudberry/pull/1048) by @reshke
* [Cherry-pick series of pg_dump related work.](https://github.com/apache/cloudberry/pull/1005) by @robozmey
* [Fix case failure caused by unstable results.](https://github.com/apache/cloudberry/pull/1071) by @songdongxiaoa2
* [CI: Enable submodule checkout and remove manual submodule update](https://github.com/apache/cloudberry/pull/1076) by @edespino
* [Remove the unused hd-cli/* from Cloudberry source](https://github.com/apache/cloudberry/pull/1073) by @tuhaihe
* [ORCA: Fix missing the aggstar in AggRef](https://github.com/apache/cloudberry/pull/1051) by @jiaqizho
* [Add RAT license audit config and compliance metadata for ASF release](https://github.com/apache/cloudberry/pull/1066) by @edespino
* [Cleanup the `deploy/*` dir](https://github.com/apache/cloudberry/pull/1090) by @tuhaihe
* [Fix incorrect usage of gp_versionstr in pg_upgrade version check](https://github.com/apache/cloudberry/pull/1063) by @yjhjstz
* [PAX: Fix buffer overflow in pax rmgr desc function](https://github.com/apache/cloudberry/pull/1088) by @gfphoenix78
* [Doc: update the brand to Cloudberry](https://github.com/apache/cloudberry/pull/1094) by @tuhaihe
* [Upgrade PyYAML from 5.3.1 to 5.4.1](https://github.com/apache/cloudberry/pull/1080) by @tuhaihe
* [Update PyGreSQL license and remove legacy files and exclusions](https://github.com/apache/cloudberry/pull/1102) by @edespino
* [Refactor Extend Protocol in libpq for Binary Data Handling](https://github.com/apache/cloudberry/pull/1098) by @avamingli
* [Update the relation pattern to be more precise](https://github.com/apache/cloudberry/pull/1106) by @gfphoenix78
* [Fix compile warnings/errors](https://github.com/apache/cloudberry/pull/1107) by @gfphoenix78
* [Replace Pylint with Ruff for Python linting](https://github.com/apache/cloudberry/pull/1079) by @edespino
* [Ignore PAX file pax-cdbinit--1.0.sql](https://github.com/apache/cloudberry/pull/1108) by @avamingli
* [Fix Pax build error in Rocky Linux 8](https://github.com/apache/cloudberry/pull/1105) by @gongxun0928
* [Use callback instead of calling ExecFilterJunk()](https://github.com/apache/cloudberry/pull/1059) by @zhangyue-hashdata
* [[AQUMV] Add cases of INSERT-SELECT queries using materialized views.](https://github.com/apache/cloudberry/pull/1110) by @avamingli
* [Doc: add dependency setup instructions for PAX](https://github.com/apache/cloudberry/pull/1109) by @tuhaihe
* [PAX: make `cmake_minimum_required()` check at top](https://github.com/apache/cloudberry/pull/1099) by @tuhaihe
* [[AQUMV] Store view query in gp_matview_aux for view matching.](https://github.com/apache/cloudberry/pull/1117) by @avamingli
* [Change PAX Plugin to Be Disabled by Default](https://github.com/apache/cloudberry/pull/1081) by @tuhaihe
* [performance: Change the default value of pax_enable_debug to false](https://github.com/apache/cloudberry/pull/1093) by @gongxun0928
* [fix coredump in interconnect_abort_callback](https://github.com/apache/cloudberry/pull/1124) by @gongxun0928
* [ORCA: Support two step window function](https://github.com/apache/cloudberry/pull/1014) by @jiaqizho
* [Update the version generation logic and info](https://github.com/apache/cloudberry/pull/929) by @tuhaihe
* [Fix unstable case of auto_explain.](https://github.com/apache/cloudberry/pull/1127) by @songdongxiaoa2
* [Fix: Core happend when calling pg_relation_size on root partitioned table with PAX AM](https://github.com/apache/cloudberry/pull/1128) by @jiaqizho
* [Fix incorrect strncmp usage when comparing access method names.](https://github.com/apache/cloudberry/pull/1131) by @yjhjstz
* [[AQUMV] Fix materialized view rename to also update gp_matview_aux](https://github.com/apache/cloudberry/pull/1122) by @avamingli
* [[ORCA] Fix compile warning.](https://github.com/apache/cloudberry/pull/1132) by @avamingli
* [Add ASF incubation DISCLAIMER file for release compliance](https://github.com/apache/cloudberry/pull/1137) by @edespino
* [Add Apache RAT license metadata for PAX storage C++ submodules](https://github.com/apache/cloudberry/pull/1136) by @edespino
* [Fix case fail caused by change the default value of pax_enable_debug ](https://github.com/apache/cloudberry/pull/1133) by @songdongxiaoa2
* [Doc: add DeepWiki Badge to README.md](https://github.com/apache/cloudberry/pull/1113) by @tuhaihe
* [Fix unstable scan rows caused by limit squelch.](https://github.com/apache/cloudberry/pull/1140) by @songdongxiaoa2
* [[AQUMV] Remove aqumv_adjust_simple_query](https://github.com/apache/cloudberry/pull/1138) by @avamingli
* [Support new `VERSION`/`BUILD_NUMBER` files for non-Git versioning fallback](https://github.com/apache/cloudberry/pull/1135) by @edespino
* [Fix format attribute for gp_fatal_log to avoid clang build warning](https://github.com/apache/cloudberry/pull/1134) by @yjhjstz

## New Contributors
* @weinan003 made their first contribution in https://github.com/apache/cloudberry/pull/613
* @zhangyue-hashdata made their first contribution in https://github.com/apache/cloudberry/pull/646
* @x4m made their first contribution in https://github.com/apache/cloudberry/pull/666
* @leborchuk made their first contribution in https://github.com/apache/cloudberry/pull/678
* @yihong0618 made their first contribution in https://github.com/apache/cloudberry/pull/707
* @hyongtao-db made their first contribution in https://github.com/apache/cloudberry/pull/774
* @chipitsine made their first contribution in https://github.com/apache/cloudberry/pull/836
* @Tao-Ma made their first contribution in https://github.com/apache/cloudberry/pull/828
* @Mulily0513 made their first contribution in https://github.com/apache/cloudberry/pull/885
* @tenderwg made their first contribution in https://github.com/apache/cloudberry/pull/911
* @robozmey made their first contribution in https://github.com/apache/cloudberry/pull/1005

**Full Changelog**: https://github.com/apache/cloudberry/compare/1.6.0...2.0.0-incubating-rc1