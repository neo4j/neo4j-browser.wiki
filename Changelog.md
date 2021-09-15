
## 4.3.4

- Include pathname in redirect to fix SSO PR: [#1528](https://github.com/neo4j/neo4j-browser/pull/1528)


## 4.3.3

- Fix issues with trailing spaces in commands PR: [#1503](https://github.com/neo4j/neo4j-browser/pull/1503)

- Fix incorrect warnings about missing params in cypher queries PR: [#1504](https://github.com/neo4j/neo4j-browser/pull/1504)

- Fix main editor fullscreen resize bug PR: [#1512](https://github.com/neo4j/neo4j-browser/pull/1512)


## 4.3.2

- Fix bug where whitespace was not preserved in result PR: [#1439](https://github.com/neo4j/neo4j-browser/pull/1439)

- Replace gifs with compressed mp4 PR: [#1412](https://github.com/neo4j/neo4j-browser/pull/1412)

- Improve movement in wrapped lines PR: [#1450](https://github.com/neo4j/neo4j-browser/pull/1450)

- Improve table view PR: [#1453](https://github.com/neo4j/neo4j-browser/pull/1453)

- Add hash to filenames of webpack split/chunk bundles, to prevent crash on switching browser versions PR: [#1458](https://github.com/neo4j/neo4j-browser/pull/1458)

- Refresh plan statistics after re-run the query PR: [#1455](https://github.com/neo4j/neo4j-browser/pull/1455)

- Prevent crash on database connection lost PR: [#1463](https://github.com/neo4j/neo4j-browser/pull/1463)

- Update csv export serializer to escape newlines PR: [#1470](https://github.com/neo4j/neo4j-browser/pull/1470)

- Increase zoom limits and individual steps PR: [#1464](https://github.com/neo4j/neo4j-browser/pull/1464)

- Fix sysinfo frame, by reading new neo4j settings PR: [#1473](https://github.com/neo4j/neo4j-browser/pull/1473)

- Add export option to favorite folder PR: [#1483](https://github.com/neo4j/neo4j-browser/pull/1483)

- do not allow sysinfo command when using system db PR: [#1487](https://github.com/neo4j/neo4j-browser/pull/1487)

- Fix css issues with fullscreen where bottom bar was hidden PR: [#1467](https://github.com/neo4j/neo4j-browser/pull/1467)

- Preview of SSO for browser PR: [#1478](https://github.com/neo4j/neo4j-browser/pull/1478)


## 4.3.1

- Re-add populating main editor with cmd+click PR: [#1403](https://github.com/neo4j/neo4j-browser/pull/1403)

- Fix issue where sandbox showed "Connecting.." banner even when connected PR: [#1415](https://github.com/neo4j/neo4j-browser/pull/1415)

- Frame UI updates including new frame button positions PR: [#1427](https://github.com/neo4j/neo4j-browser/pull/1427)

- Improve styling of new sidebar guides PR: [#1406](https://github.com/neo4j/neo4j-browser/pull/1406)

- Fix graph visualization performance issues for nodes with long captions PR: [#1429](https://github.com/neo4j/neo4j-browser/pull/1429)

- Bump driver to 4.3.1 PR: [#1432](https://github.com/neo4j/neo4j-browser/pull/1432)

- Focus reusable editor on edit PR: [#1437](https://github.com/neo4j/neo4j-browser/pull/1437)


## 4.3.0

- Add 4.3 cypher keywords PR: [#1411](https://github.com/neo4j/neo4j-browser/pull/1411)

- Add support for home database PR: [#1410](https://github.com/neo4j/neo4j-browser/pull/1410)

- Upgrade to driver 4.3.0 PR: [#1414](https://github.com/neo4j/neo4j-browser/pull/1414)

- Add support for browser.retain_editor_history setting PR: [#1419](https://github.com/neo4j/neo4j-browser/pull/1419)


## 4.2.6

- Remove "Are you sure you want to close this" modal PR: [#1355](https://github.com/neo4j/neo4j-browser/pull/1355)

- Give monaco search widget proper focus PR: [#1367](https://github.com/neo4j/neo4j-browser/pull/1367)

- Add guides to sidebar PR: [#1354](https://github.com/neo4j/neo4j-browser/pull/1354)

- Use last db instead of default db where possible PR: [#1370](https://github.com/neo4j/neo4j-browser/pull/1370)

- Add aura promotion in community PR: [#1378](https://github.com/neo4j/neo4j-browser/pull/1378)

- Neo4j Logo updates PR: [#1379](https://github.com/neo4j/neo4j-browser/pull/1379)


## 4.2.5

- Fix issue where Monaco command palette would be partially hidden PR: [#1312](https://github.com/neo4j/neo4j-browser/pull/1312)

- Auto-close single quotes in cypher editor PR: [#1307](https://github.com/neo4j/neo4j-browser/pull/1307)

- Fix text view font issues PR: [#1306](https://github.com/neo4j/neo4j-browser/pull/1306)

- Fix regressions in editor font weight PR: [#1314](https://github.com/neo4j/neo4j-browser/pull/1314)

- Improve cypher editor warnings positions PR: [#1313](https://github.com/neo4j/neo4j-browser/pull/1313)

- Restore previous behavior for clicking to edit favorite content PR: [#1317](https://github.com/neo4j/neo4j-browser/pull/1317)

- Fix an issue with query history not being reset in some cases PR: [#1316](https://github.com/neo4j/neo4j-browser/pull/1316)


## 4.2.4

- Fix favorites sidebar bug PR: [#1308](https://github.com/neo4j/neo4j-browser/pull/1308)


## 4.2.3

- Introducing new editor powered by Monaco PR: [#1248](https://github.com/neo4j/neo4j-browser/pull/1248)

- Make commands editable and re-usable PR: [#1268](https://github.com/neo4j/neo4j-browser/pull/1268)

- Fix bug on Bolt URL scheme changing on refresh PR: [#1269](https://github.com/neo4j/neo4j-browser/pull/1269)

- Improve performance when receiving large query results PR: [#1274](https://github.com/neo4j/neo4j-browser/pull/1274)

- Frame button interaction changes PR: [#1280](https://github.com/neo4j/neo4j-browser/pull/1280)

- Fix bug when closing a frame with a running query PR: [#1281](https://github.com/neo4j/neo4j-browser/pull/1281)

- Canny Support PR: [#1282](https://github.com/neo4j/neo4j-browser/pull/1282)

- Favorites ux refresh PR: [#1278](https://github.com/neo4j/neo4j-browser/pull/1278)

- Fix dragging favorites outside of folders PR: [#1286](https://github.com/neo4j/neo4j-browser/pull/1286)

- Updated :play intro with new screenshots and text. PR: [#1283](https://github.com/neo4j/neo4j-browser/pull/1283)


## 4.2.2

- Bump Neo4j driver to 4.2.2 PR: [#1265](https://github.com/neo4j/neo4j-browser/pull/1265)

- Update how browser detects and behaves in different environments (Aura) PR: [#1266](https://github.com/neo4j/neo4j-browser/pull/1266)


## 4.2.1

- Fix for fullscreen not growing to full size PR: [#1231](https://github.com/neo4j/neo4j-browser/pull/1231)

- Disable test for feature not in aura PR: [#1236](https://github.com/neo4j/neo4j-browser/pull/1236)

- Update cypher editor with new keywords PR: [#1240](https://github.com/neo4j/neo4j-browser/pull/1240)

- Update "create index" examples to use new syntax PR: [#1239](https://github.com/neo4j/neo4j-browser/pull/1239)

- Add color to relationships in sidebar PR: [#1232](https://github.com/neo4j/neo4j-browser/pull/1232)

- Fix issue where users couldn't be added when on a cluster PR: [#1238](https://github.com/neo4j/neo4j-browser/pull/1238)

- Update connection form to better reflect aura usage PR: [#1235](https://github.com/neo4j/neo4j-browser/pull/1235)

- Removed information about creating a new db in :play movies PR: [#1245](https://github.com/neo4j/neo4j-browser/pull/1245)

- Allow zoom buttons on small frames (with settings config) PR: [#1246](https://github.com/neo4j/neo4j-browser/pull/1246)

- Add `:server disconnect` link to the sidebar PR: [#1252](https://github.com/neo4j/neo4j-browser/pull/1252)

- Update documentation drawer look & feel PR: [#1250](https://github.com/neo4j/neo4j-browser/pull/1250)


## 4.1.3

- Add useragent when to neo4j-driver config PR: [#1195](https://github.com/neo4j/neo4j-browser/pull/1195)

- Add support for browser.remote_content_hostname_allowlist PR: [#1196](https://github.com/neo4j/neo4j-browser/pull/1196)

- Update :server connect form to pick database PR: [#1194](https://github.com/neo4j/neo4j-browser/pull/1194)

- Info about lack of some data in sysinfo for non-legacy community version PR: [#1208](https://github.com/neo4j/neo4j-browser/pull/1208)

- Add support for storing scripts as project files when in a desktop environment (for desktop versions that support it) PR: [#1209](https://github.com/neo4j/neo4j-browser/pull/1209)

- Initial Monaco Editor implementation PR: [#1213](https://github.com/neo4j/neo4j-browser/pull/1213)

- Add favorites and saved scripts from result frame PR: [#1211](https://github.com/neo4j/neo4j-browser/pull/1211)

- Do not store connection passwords in local storage before receiving neo4j config PR: [#1219](https://github.com/neo4j/neo4j-browser/pull/1219)


## 4.1.2

- Re-add esc as shortcut PR: [#1187](https://github.com/neo4j/neo4j-browser/pull/1187)

- Clear resets favorite PR: [#1189](https://github.com/neo4j/neo4j-browser/pull/1189)


## 4.1.1

- Update change password form to avoid overlap with password manager icons PR: [#1134](https://github.com/neo4j/neo4j-browser/pull/1134)

- Fix comment issue in multi statement commands PR: [#1140](https://github.com/neo4j/neo4j-browser/pull/1140)

- Update UX on :style usage PR: [#1141](https://github.com/neo4j/neo4j-browser/pull/1141)

- Fix text position in GraphComponent for rtl languages PR: [#1145](https://github.com/neo4j/neo4j-browser/pull/1145)

- Improve editor view sizes (single-line, card view and fullscreen) PR: [#1155](https://github.com/neo4j/neo4j-browser/pull/1155)

- Add multi statement query warning when multi statement is disabled PR: [#1157](https://github.com/neo4j/neo4j-browser/pull/1157)

- Make editor a frame that has control buttons PR: [#1159](https://github.com/neo4j/neo4j-browser/pull/1159)

- Add new keyboard shortcut to toggle editor full-screen PR: [#1161](https://github.com/neo4j/neo4j-browser/pull/1161)

- Fix fullscreen issue in safari PR: [#1167](https://github.com/neo4j/neo4j-browser/pull/1167)

- Recognize new Neo4j Aura editions PR: [#1168](https://github.com/neo4j/neo4j-browser/pull/1168)


## 4.1.0

- Vertical align result table cell values at row top PR: [#1123](https://github.com/neo4j/neo4j-browser/pull/1123)

- Update the UI color schemes (dark, light, contrast) PR: [#1122](https://github.com/neo4j/neo4j-browser/pull/1122)

- Upgrade neo4j-driver to 4.1.0 PR: [#1125](https://github.com/neo4j/neo4j-browser/pull/1125)

- Mdx guide support PR: [#1105](https://github.com/neo4j/neo4j-browser/pull/1105)

- Fix integer rendering in table recursively + JSON export PR: [#1126](https://github.com/neo4j/neo4j-browser/pull/1126)


## 4.0.11

- Fix reading server configuration with the `PUBLIC` user role PR: [#1121](https://github.com/neo4j/neo4j-browser/pull/1121)


## 4.0.10

- Fix displaying large integers in new table correctly PR: [#1116](https://github.com/neo4j/neo4j-browser/pull/1116)


## 4.0.9

- Support new bolt schemes PR: [#1098](https://github.com/neo4j/neo4j-browser/pull/1098)

- Add sidebar links to browser release, changelog, and developer pages PR: [#1101](https://github.com/neo4j/neo4j-browser/pull/1101)

- Fix reading `username` from connectURL param PR: [#1102](https://github.com/neo4j/neo4j-browser/pull/1102)

- Add re-run button to all frame types PR: [#1104](https://github.com/neo4j/neo4j-browser/pull/1104)

- Fix auth scheme error from driver when auth is disabled + reflect auth status on `:server connect` frame PR: [#1103](https://github.com/neo4j/neo4j-browser/pull/1103)

- Fix sending tx metadata with each query PR: [#1106](https://github.com/neo4j/neo4j-browser/pull/1106)

- Fix only executing relevant background queries (auth, cluster) PR: [#1107](https://github.com/neo4j/neo4j-browser/pull/1107)

- Add a more performant result table PR: [#1090](https://github.com/neo4j/neo4j-browser/pull/1090)

- Add memory allocation to plan output if provided by Neo4j PR: [#1111](https://github.com/neo4j/neo4j-browser/pull/1111)


## 4.0.8

- Enable multi statement mode in editor by default PR: [#1089](https://github.com/neo4j/neo4j-browser/pull/1089)

- Use new plan field ‘Details’ to plan visualization (for Neo4j versions where it exists) PR: [#1092](https://github.com/neo4j/neo4j-browser/pull/1092)

- Fix so browser doesn't execute meta query on system db PR: [#1094](https://github.com/neo4j/neo4j-browser/pull/1094)

- More reliable connection status check PR: [#1096](https://github.com/neo4j/neo4j-browser/pull/1096)


## 4.0.7

- Fix initial load behavior when opened in Neo4j Desktop without an active db. PR: [#1086](https://github.com/neo4j/neo4j-browser/pull/1086)


## 4.0.6

- Auto-run `:play` commands when sent with URL params (deep-link) PR: [#1072](https://github.com/neo4j/neo4j-browser/pull/1072)

- Reuse `:help` and `:play` frames by building frame stacks from internal link clicks PR: [#1074](https://github.com/neo4j/neo4j-browser/pull/1074)

- Style start frame to look better in different resolutions PR: [#1075](https://github.com/neo4j/neo4j-browser/pull/1075)


## 4.0.5

- Fix reacting to deep links when in Neo4j Desktop environment PR: [#1062](https://github.com/neo4j/neo4j-browser/pull/1062)

- Fix re-run for Cypher queries to target original DB PR: [#1061](https://github.com/neo4j/neo4j-browser/pull/1061)

- Fix scroll to top bug when a frame was deleted PR: [#1065](https://github.com/neo4j/neo4j-browser/pull/1065)


## 4.0.3

- Use best practices driver transaction functions by default PR: [#1048](https://github.com/neo4j/neo4j-browser/pull/1048)

- Fix HTML rendering issues on query results PR: [#1054](https://github.com/neo4j/neo4j-browser/pull/1054)

- Correct tab order in change password form PR: [#1055](https://github.com/neo4j/neo4j-browser/pull/1055)

- Make node 12 the default (using .nvmrc file) build env PR: [#1058](https://github.com/neo4j/neo4j-browser/pull/1058)

- Add `:help auto` + link to it from relevant errors and docs PR: [#1057](https://github.com/neo4j/neo4j-browser/pull/1057)


## 4.0.2

- Prefer `bolt_routing` URL from discovery if it exists PR: [#1012](https://github.com/neo4j/neo4j-browser/pull/1012)

- Format node/relationship counts in sidebar, inspector and legend PR: [#1008](https://github.com/neo4j/neo4j-browser/pull/1008) Issue(s): #953

- Update SchemaFrame styling PR: [#1013](https://github.com/neo4j/neo4j-browser/pull/1013)

- User feedback running system commands PR: [#1017](https://github.com/neo4j/neo4j-browser/pull/1017)

- Fix versioned links to external docs PR: [#1019](https://github.com/neo4j/neo4j-browser/pull/1019)

- Suggest strong passwords in change-password frame PR: [#1010](https://github.com/neo4j/neo4j-browser/pull/1010)

- Update neo4j-driver to 4.0.1 PR: [#1022](https://github.com/neo4j/neo4j-browser/pull/1022)

- Query plans view expanded by default PR: [#1020](https://github.com/neo4j/neo4j-browser/pull/1020)

- Fix bug where `NaN` was displayed as `null` in result view PR: [#1026](https://github.com/neo4j/neo4j-browser/pull/1026)

- Add new Cypher syntax to `:help cypher` PR: [#1027](https://github.com/neo4j/neo4j-browser/pull/1027)

- Fixes viz bug when expand -> dismiss -> expand nodes. PR: [#1031](https://github.com/neo4j/neo4j-browser/pull/1031) Issue(s): #905

- Add URL param support for populating editor with Cypher and parameters PR: [#956](https://github.com/neo4j/neo4j-browser/pull/956)

- Fix `:param` when returning an implicit object with newlines PR: [#1040](https://github.com/neo4j/neo4j-browser/pull/1040)

- Use GraphQL version of Relate-API when available (in Neo4j Desktop) PR: [#979](https://github.com/neo4j/neo4j-browser/pull/979)

- Fix indexes not showing on 4.0 with the `:schema` command PR: [#1041](https://github.com/neo4j/neo4j-browser/pull/1041)

- Allow database names to be escaped with back ticks with the `:use` command PR: [#1042](https://github.com/neo4j/neo4j-browser/pull/1042)


## 4.0.1

- Only show each database once in :dbs output PR: [#1006](https://github.com/neo4j/neo4j-browser/pull/1006)

- Check if db exists before switching to it, throw if not PR: [#1007](https://github.com/neo4j/neo4j-browser/pull/1007)

- Update neo4j-driver to 4.0.0 PR: [#1009](https://github.com/neo4j/neo4j-browser/pull/1009)


## 4.0.0

- Various small improvements to sysinfo PR: [#975](https://github.com/neo4j/neo4j-browser/pull/975)

- Enable database switching with `:use xx` in multi-statement command PR: [#993](https://github.com/neo4j/neo4j-browser/pull/993)

- Fix errors in community edition PR: [#999](https://github.com/neo4j/neo4j-browser/pull/999)

- Make neo4j-browser compatible with future versions of Neo4j PR: [#1001](https://github.com/neo4j/neo4j-browser/pull/1001)


## 3.2.26

- Fix various UI glitches PR: [#984](https://github.com/neo4j/neo4j-browser/pull/984)

- Don’t auto-connect without credentials PR: [#985](https://github.com/neo4j/neo4j-browser/pull/985)

- Bring back JSON data export PR: [#986](https://github.com/neo4j/neo4j-browser/pull/986)

- Fix "Force password change" on `:server user add` PR: [#987](https://github.com/neo4j/neo4j-browser/pull/987)


## 3.2.25

- More robust `:server change-password` in a clustered system PR: [#980](https://github.com/neo4j/neo4j-browser/pull/980)


## 3.2.24

- Request discovery endpoint in cloud env PR: [#981](https://github.com/neo4j/neo4j-browser/pull/981)


## 3.2.23

- Revert "Use GraphQL version of Relate-API when available (in Neo4j Desktop)" PR: [#978](https://github.com/neo4j/neo4j-browser/pull/978)


## 3.2.22

- Use GraphQL version of Relate-API when available (in Neo4j Desktop) PR: [#969](https://github.com/neo4j/neo4j-browser/pull/969)

- Fix regression in `write-code` guide name PR: [#977](https://github.com/neo4j/neo4j-browser/pull/977)


## 3.2.21

- Drag and drop cypher and grass files anywhere to import PR: [#936](https://github.com/neo4j/neo4j-browser/pull/936)

- Upgrade neo4j-driver to 1.7.5 PR: [#938](https://github.com/neo4j/neo4j-browser/pull/938)

- Detect operating enviromentments more generically PR: [#937](https://github.com/neo4j/neo4j-browser/pull/937)

- Handle Infinity and -Infinity results correctly  PR: [#950](https://github.com/neo4j/neo4j-browser/pull/950)

- Now displaying clickable urls in table and graph views PR: [#952](https://github.com/neo4j/neo4j-browser/pull/952)

- Export :history PR: [#954](https://github.com/neo4j/neo4j-browser/pull/954)

- Give user more connection feedback + add connection timeout configuration PR: [#955](https://github.com/neo4j/neo4j-browser/pull/955)

- Export query result records as JSON PR: [#957](https://github.com/neo4j/neo4j-browser/pull/957)

- Support additional `:param` definition. See `:help params` in neo4j-browser for instructions. PR: [#962](https://github.com/neo4j/neo4j-browser/pull/962)

- UI fixes on `:server user add` and `:server user list` commands PR: [#974](https://github.com/neo4j/neo4j-browser/pull/974)


## 3.2.20

- Escape auto-completed labels, types and property keys in editor. PR: [#926](https://github.com/neo4j/neo4j-browser/pull/926)

- Upgrade to neo4j-driver version 1.7.4 PR: [#930](https://github.com/neo4j/neo4j-browser/pull/930)


## 3.2.19

- Block background queries until the prev is finished PR: [#914](https://github.com/neo4j/neo4j-browser/pull/914)

- Updates to dark theme PR: [#918](https://github.com/neo4j/neo4j-browser/pull/918)

- Fix retain credentials info on connect frame PR: [#920](https://github.com/neo4j/neo4j-browser/pull/920)


## 3.2.18

- Add tx metadata to queries that's generated by user actions PR: [#910](https://github.com/neo4j/neo4j-browser/pull/910)

- Fix subgraphs not displaying correctly under certain circumstances PR: [#913](https://github.com/neo4j/neo4j-browser/pull/913) Issue(s): #912

- Show query termination message when closing frame that has an active query PR: [#911](https://github.com/neo4j/neo4j-browser/pull/911)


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

