
## 3.2.17

- Use less resource intensive background requests PR: [#898](https://github.com/neo4j/neo4j-browser/pull/898)

- Fix `[object Object]` for integers in viz for  PathSegments PR: [#897](https://github.com/neo4j/neo4j-browser/pull/897)

- Fix user management UI in Community Edition PR: [#900](https://github.com/neo4j/neo4j-browser/pull/900) Issue(s): https://github.com/neo4j/neo4j-browser/issues/899


## 3.2.16

- Support Neo4j Kerberos auth when in a Neo4j Desktop environment PR: [#863](https://github.com/neo4j/neo4j-browser/pull/863)

- Fix `:help keys` in dark mode PR: [#891](https://github.com/neo4j/neo4j-browser/pull/891) Issue(s): https://github.com/neo4j/neo4j-browser/issues/889

- Add link `:server user list` to admin section of db sidebar PR: [#893](https://github.com/neo4j/neo4j-browser/pull/893)

- Fix hidden error on re-run when going from success -> error result PR: [#890](https://github.com/neo4j/neo4j-browser/pull/890)

- Keep bolt connections alive in web workers PR: [#888](https://github.com/neo4j/neo4j-browser/pull/888)


## 3.2.15

- Support deep links via Neo4j Desktop PR: [#880](https://github.com/neo4j/neo4j-browser/pull/880)


## 3.2.14

- New format for tx metadata for logs PR: [#861](https://github.com/neo4j/neo4j-browser/pull/861)

- Fix application crash when killing a query from `:queries` frame PR: [#862](https://github.com/neo4j/neo4j-browser/pull/862)

- Fix (extremely) slow data parsing in certain cases PR: [#875](https://github.com/neo4j/neo4j-browser/pull/875) Issue(s): https://github.com/neo4j/neo4j-browser/issues/873

- Replace and add more viz styling colors PR: [#878](https://github.com/neo4j/neo4j-browser/pull/878)

- Collapse manually expanded nodes in the viz PR: [#877](https://github.com/neo4j/neo4j-browser/pull/877) Issue(s): https://github.com/neo4j/neo4j-browser/issues/867, https://github.com/neo4j/neo4j-browser/issues/684

- Upgrade neo4j-driver to 1.7.2 PR: [#879](https://github.com/neo4j/neo4j-browser/pull/879)


## 3.2.12

- Add support for GraSS selectors (node labels and rel types) containing a `.` PR: [#859](https://github.com/neo4j/neo4j-browser/pull/859) Issue(s): https://github.com/neo4j/neo4j-browser/issues/809

- Remote guides - resovle config ’*’ to default whitelist PR: [#860](https://github.com/neo4j/neo4j-browser/pull/860)


## 3.2.11

- Introduce experimental features section in Settings PR: [#837](https://github.com/neo4j/neo4j-browser/pull/837)

- Enable fullscreen ability for `:queries` frame PR: [#838](https://github.com/neo4j/neo4j-browser/pull/838)

- Update icons PR: [#829](https://github.com/neo4j/neo4j-browser/pull/829)

- Fix auto-completed relationships not showing in viz legend on first render PR: [#840](https://github.com/neo4j/neo4j-browser/pull/840)

- Fix nested :params bug PR: [#843](https://github.com/neo4j/neo4j-browser/pull/843) Issue(s): https://github.com/neo4j/neo4j-browser/issues/645

- Update neo4j-driver to 1.7 and send transaction metadata with Cypher queries PR: [#848](https://github.com/neo4j/neo4j-browser/pull/848)

- Fix stream rendering issues in IE 11 PR: [#851](https://github.com/neo4j/neo4j-browser/pull/851)

- Add `Order` to plan output if it exists PR: [#852](https://github.com/neo4j/neo4j-browser/pull/852)

- Let the configuration initCmd be empty PR: [#850](https://github.com/neo4j/neo4j-browser/pull/850) Issue(s): https://github.com/neo4j/neo4j-browser/issues/780

- Show message if neo4j-browser is opened without an active graph in a Neo4j Desktop environment PR: [#856](https://github.com/neo4j/neo4j-browser/pull/856)

- Update links to documentation in the docs sidebar PR: [#854](https://github.com/neo4j/neo4j-browser/pull/854)


## 3.2.10

- Fix neo4j-browser not working properly when db auth is disabled PR: [#832](https://github.com/neo4j/neo4j-browser/pull/832)

- Fix rare neo4j-browser crash when clicking on yellow Cypher warning triangle PR: [#834](https://github.com/neo4j/neo4j-browser/pull/834) Issue(s): #831

- Future proof Neo4j Desktop integration by using the `url` field in connection info. PR: [#833](https://github.com/neo4j/neo4j-browser/pull/833)

- Fix crashing `:queries` frame in clustered environments when all members couldn't be reached PR: [#835](https://github.com/neo4j/neo4j-browser/pull/835)


## 3.2.9

- Fetch fresh version of remote guides on every request PR: [#828](https://github.com/neo4j/neo4j-browser/pull/828)

- Fix issue where editor buttons would overflow the viewport PR: [#827](https://github.com/neo4j/neo4j-browser/pull/827)


## 3.2.8

- Improve Cypher result rendering performance PR: [#824](https://github.com/neo4j/neo4j-browser/pull/824)

- Fix username not updating in sidebar when disconnecting PR: [#823](https://github.com/neo4j/neo4j-browser/pull/823)

- Prepare for Neo4j Desktop distribution PR: [#825](https://github.com/neo4j/neo4j-browser/pull/825)


## 3.2.7

- Fix `:server switch` bug in Neo4j Desktop environment PR: [#822](https://github.com/neo4j/neo4j-browser/pull/822)


## 3.2.6

- Add `:history clear` command PR: [#800](https://github.com/neo4j/neo4j-browser/pull/800)

- Add pagecache hits and misses to plan output PR: [#812](https://github.com/neo4j/neo4j-browser/pull/812)

- Add complete support for bolt+routing:// PR: [#814](https://github.com/neo4j/neo4j-browser/pull/814)

- Add Neo4j Community Forum link to sidebar PR: [#816](https://github.com/neo4j/neo4j-browser/pull/816)

- Enable users with non reader roles to connect PR: [#818](https://github.com/neo4j/neo4j-browser/pull/818)


## 3.2.5

- Add toggle for multi statement cypher editor PR: [#793](https://github.com/neo4j/neo4j-browser/pull/793)


## 3.2.3

- Fix editor to handle string literals that contain new lines PR: [#794](https://github.com/neo4j/neo4j-browser/pull/794)


## 3.2.2

- Add support for multi-statement execution PR: [#722](https://github.com/neo4j/neo4j-browser/pull/722)


## 3.2.1

- Handle changelog url building in disconnected state PR: [#787](https://github.com/neo4j/neo4j-browser/pull/787)

- Fix crashing favorites sidebar when using non latin1 characters PR: [#790](https://github.com/neo4j/neo4j-browser/pull/790)


## 3.2.0

- Fix meta query to be more performant PR: [#785](https://github.com/neo4j/neo4j-browser/pull/785)

- Switch to React 16.4 PR: [#784](https://github.com/neo4j/neo4j-browser/pull/784)


## 3.1.15

- Show the total number of nodes and relationships in db meta sidebar PR: [#781](https://github.com/neo4j/neo4j-browser/pull/781)

- Fix issue where neo4j-browser kept allocating more and more disk space PR: [#782](https://github.com/neo4j/neo4j-browser/pull/782)


## 3.1.14

- In guides allow one dynamic field to update multiple elements PR: [#771](https://github.com/neo4j/neo4j-browser/pull/771)

- Fix :style / GraSS regressions PR: [#772](https://github.com/neo4j/neo4j-browser/pull/772)


## 3.1.13

- Word break long values in db info drawer PR: [#766](https://github.com/neo4j/neo4j-browser/pull/766)

- Fix [object Object] output when returning paths with new types PR: [#762](https://github.com/neo4j/neo4j-browser/pull/762)

- Add auto refresh to sysinfo frame PR: [#757](https://github.com/neo4j/neo4j-browser/pull/757)

- Fix missing inspector items when spread over more than one line PR: [#764](https://github.com/neo4j/neo4j-browser/pull/764)

- Don’t add type hinting quotes on strings in CSV export PR: [#767](https://github.com/neo4j/neo4j-browser/pull/767)


## 3.1.12

- Upgrade neo4j-driver to 1.6.1 PR: [#754](https://github.com/neo4j/neo4j-browser/pull/754)


## 3.1.10

- Show more information on operators in plan output PR: [#749](https://github.com/neo4j/neo4j-browser/pull/749)

- Fix docs links in sidebar to point to the connected version PR: [#752](https://github.com/neo4j/neo4j-browser/pull/752)


## 3.1.9

- Upgrade neo4j-driver to 1.6.0 PR: [#747](https://github.com/neo4j/neo4j-browser/pull/747)

- Render new types correctly in visualization PR: [#748](https://github.com/neo4j/neo4j-browser/pull/748)


## 3.1.8

- Add page cache hit ratio to :sysinfo frame PR: [#713](https://github.com/neo4j/neo4j-browser/pull/713)

- Make every type of Bolt transactions use web workers PR: [#724](https://github.com/neo4j/neo4j-browser/pull/724)

- Display driver result summary in code view PR: [#729](https://github.com/neo4j/neo4j-browser/pull/729)

- Display more store sizes if they exist (Neo4j > 3.2) PR: [#737](https://github.com/neo4j/neo4j-browser/pull/737)

- Fix Cypher warning position in Warnings View PR: [#736](https://github.com/neo4j/neo4j-browser/pull/736)

- Support new Neo4j types (Neo4j 3.4) PR: [#735](https://github.com/neo4j/neo4j-browser/pull/735)

- Add new param syntax to evaluate against the server PR: [#740](https://github.com/neo4j/neo4j-browser/pull/740)


## 3.1.7

- Fix for clearing local data when not signed in to browser sync PR: [#719](https://github.com/neo4j/neo4j-browser/pull/719)

- Fix memory leak in background job PR: [#723](https://github.com/neo4j/neo4j-browser/pull/723)


## 3.1.5

- Sync styling with Browser sync PR: [#678](https://github.com/neo4j/neo4j-browser/pull/678)

- Disable editor highlighting with config option PR: [#703](https://github.com/neo4j/neo4j-browser/pull/703)

- Add more detailed error messages for known Browser/OS issues PR: [#706](https://github.com/neo4j/neo4j-browser/pull/706)

- Use latest released neo4j-driver PR: [#711](https://github.com/neo4j/neo4j-browser/pull/711)

- Fix issue of some queries getting stuck because of the shape of the result PR: [#708](https://github.com/neo4j/neo4j-browser/pull/708)

- Update :sysinfo to display 'Store sizes' jmx values PR: [#715](https://github.com/neo4j/neo4j-browser/pull/715)


## 3.1.4

- Fix issue where mapping cypher result to vis would break the app PR: [#677](https://github.com/neo4j/neo4j-browser/pull/677)


## 3.1.3

- Enable thread to execute cypher on (web worker) PR: [#670](https://github.com/neo4j/neo4j-browser/pull/670)


## 3.1.1

- Show Browser Sync banner when not accepted terms yet PR: [#669](https://github.com/neo4j/neo4j-browser/pull/669)


## 3.1.0

- Remove escaping of characters in tables views PR: [#661](https://github.com/neo4j/neo4j-browser/pull/661)

- Add visual feedback when adding new favourite, and enter 'edit favourite' mode. PR: [#663](https://github.com/neo4j/neo4j-browser/pull/663)

- Integrate with desktop API PR: [#664](https://github.com/neo4j/neo4j-browser/pull/664)


## 3.0.11

- Fix setting initial password over TLS when encryption is required PR: [#650](https://github.com/neo4j/neo4j-browser/pull/650)

- In query plan: show signature of the procedure that got called PR: [#654](https://github.com/neo4j/neo4j-browser/pull/654)

- Autologin to Browser Sync and obey server config `browser.allow_outgoing_connections` PR: [#641](https://github.com/neo4j/neo4j-browser/pull/641)

- In query plan: show the label that has been scanned PR: [#655](https://github.com/neo4j/neo4j-browser/pull/655)

- Fix viz bug where boolean captions didn't show up on graph elements PR: [#657](https://github.com/neo4j/neo4j-browser/pull/657)

- Add 3rd party LICENSES.txt and NOTICE.txt PR: [#659](https://github.com/neo4j/neo4j-browser/pull/659)


## 3.0.8

- Fix various bugs in editor Cypher parsing PR: [#642](https://github.com/neo4j/neo4j-browser/pull/642)

- Fix Browser not being able to run cypher queries when using TLS and self signed certs PR: [#644](https://github.com/neo4j/neo4j-browser/pull/644)


## 3.0.7

- Fix null not rendering in table view results PR: [#633](https://github.com/neo4j/neo4j-browser/pull/633)

- Fix generated query for sidebar meta items named ‘*’ PR: [#634](https://github.com/neo4j/neo4j-browser/pull/634)

- Update neo4j-driver to 1.4.0 PR: [#639](https://github.com/neo4j/neo4j-browser/pull/639)


## 3.0.6

- Fix display of zero length paths PR: [#604](https://github.com/neo4j/neo4j-browser/pull/604)

- Fix expand/collapse of plan results in all levels PR: [#610](https://github.com/neo4j/neo4j-browser/pull/610)

- Fix display of Neo4j integers in Cypher result frames PR: [#619](https://github.com/neo4j/neo4j-browser/pull/619)

- Fix cypher result exports PR: [#611](https://github.com/neo4j/neo4j-browser/pull/611)

- Use separate thread for running cypher queries PR: [#591](https://github.com/neo4j/neo4j-browser/pull/591)

- Fix x overflow in frames with %-width in IE 11 PR: [#626](https://github.com/neo4j/neo4j-browser/pull/626)

- Add ability to download a query plan as png PR: [#624](https://github.com/neo4j/neo4j-browser/pull/624)

- Sort keys when inspecting nodes PR: [#630](https://github.com/neo4j/neo4j-browser/pull/630)


## 3.0.5

- Add dark theme PR: [#581](https://github.com/neo4j/neo4j-browser/pull/581)

- Add cluster role, db filename and total store size to sidebar PR: [#566](https://github.com/neo4j/neo4j-browser/pull/566)

- Introduce fetching client configuration from a remote JSON file PR: [#552](https://github.com/neo4j/neo4j-browser/pull/552)

- Only display truthy connection data in the browser title PR: [#585](https://github.com/neo4j/neo4j-browser/pull/585)

- Fix sluggish experience when having hundreds of thousands meta items PR: [#595](https://github.com/neo4j/neo4j-browser/pull/595)

- Add support for setting browser `:config` with objects PR: [#594](https://github.com/neo4j/neo4j-browser/pull/594)

- Fix app break when no events in UDC state PR: [#598](https://github.com/neo4j/neo4j-browser/pull/598)

- Save/Edit favorite in editor PR: [#593](https://github.com/neo4j/neo4j-browser/pull/593)

- Bring back `:style` command PR: [#602](https://github.com/neo4j/neo4j-browser/pull/602)

- Honor url whitelist when fetching remote grass files PR: [#600](https://github.com/neo4j/neo4j-browser/pull/600)

- Fixes mapping issue when using :sysinfo with HA PR: [#599](https://github.com/neo4j/neo4j-browser/pull/599)

- Don't add repeated executed commands to history PR: [#609](https://github.com/neo4j/neo4j-browser/pull/609)


## 3.0.4

- Parse server config duration strings correctly PR: [#563](https://github.com/neo4j/neo4j-browser/pull/563)


## 3.0.2

- Define URL to connect to with URL param 'connectURL' PR: [#500](https://github.com/neo4j/neo4j-browser/pull/500)

- Fix slow loading of user and system info in database drawer PR: [#497](https://github.com/neo4j/neo4j-browser/pull/497)

- Fix editor error when writing Cypher LOAD CSV or referencing non existing indexes PR: [#517](https://github.com/neo4j/neo4j-browser/pull/517)

- Read and act on server config retain_connection_credentials PR: [#498](https://github.com/neo4j/neo4j-browser/pull/498)

- Fix failure to parse server config browser.remote_content_hostname_whitelist PR: [#521](https://github.com/neo4j/neo4j-browser/pull/521)

- Make the Browser commands case insensitive PR: [#524](https://github.com/neo4j/neo4j-browser/pull/524)

- Fix missing scrollbars in left drawer in some web browsers PR: [#523](https://github.com/neo4j/neo4j-browser/pull/523)

- Style table view and just show relevant information PR: [#516](https://github.com/neo4j/neo4j-browser/pull/516)

- Backtick meta items in auto generated queries from drawer PR: [#536](https://github.com/neo4j/neo4j-browser/pull/536)

- Fix login for restricted users PR: [#537](https://github.com/neo4j/neo4j-browser/pull/537)

- Fix broken elapsed time in :queries frame PR: [#538](https://github.com/neo4j/neo4j-browser/pull/538)

- Present total db hits and time stats in PROFILE View PR: [#534](https://github.com/neo4j/neo4j-browser/pull/534)

- Bring back `:server status` command. PR: [#532](https://github.com/neo4j/neo4j-browser/pull/532)

- Escape backticks in meta item queries PR: [#549](https://github.com/neo4j/neo4j-browser/pull/549)

- Fix for sensitive dropdown menu closing too easy PR: [#545](https://github.com/neo4j/neo4j-browser/pull/545)

- Fix indicator being at start of line in error messages PR: [#544](https://github.com/neo4j/neo4j-browser/pull/544)

- Update document title with connected username and host PR: [#546](https://github.com/neo4j/neo4j-browser/pull/546)

- Listen for config maxFrames and enforce that limit in stream PR: [#541](https://github.com/neo4j/neo4j-browser/pull/541)

- Add support for handling multiple commands from browser.post_connect_cmd PR: [#548](https://github.com/neo4j/neo4j-browser/pull/548)

- Limit number of meta items shown in db drawer PR: [#550](https://github.com/neo4j/neo4j-browser/pull/550)

- Try to fetch guide remotely if not found locally PR: [#483](https://github.com/neo4j/neo4j-browser/pull/483)

- Add slider to text view statusbar PR: [#540](https://github.com/neo4j/neo4j-browser/pull/540)

- Fix unstable guide pagination PR: [#555](https://github.com/neo4j/neo4j-browser/pull/555)

- Fix :help input with space PR: [#554](https://github.com/neo4j/neo4j-browser/pull/554)

- Fix for collected graph items now showing up in viz PR: [#531](https://github.com/neo4j/neo4j-browser/pull/531)

- Fix missing auth headers on local `:GET`, `:POST` etc command requests PR: [#559](https://github.com/neo4j/neo4j-browser/pull/559)

- Fix cursor sometimes resetting to start position PR: [#561](https://github.com/neo4j/neo4j-browser/pull/561)

