
## 3.2.8

- Improve Cypher result rendering performance

- Fix username not updating in sidebar when disconnecting

- Prepare for Neo4j Desktop distribution


## 3.2.7

- Fix `:server switch` bug in Neo4j Desktop environment


## 3.2.6

- Add `:history clear` command

- Add pagecache hits and misses to plan output

- Add complete support for bolt+routing://

- Add Neo4j Community Forum link to sidebar

- Enable users with non reader roles to connect


## 3.2.5

- Add toggle for multi statement cypher editor


## 3.2.3

- Fix editor to handle string literals that contain new lines


## 3.2.2

- Add support for multi-statement execution


## 3.2.1

- Handle changelog url building in disconnected state

- Fix crashing favorites sidebar when using non latin1 characters


## 3.2.0

- Fix meta query to be more performant

- Switch to React 16.4


## 3.1.15

- Show the total number of nodes and relationships in db meta sidebar

- Fix issue where neo4j-browser kept allocating more and more disk space


## 3.1.14

- In guides allow one dynamic field to update multiple elements

- Fix :style / GraSS regressions


## 3.1.13

- Word break long values in db info drawer

- Fix [object Object] output when returning paths with new types

- Add auto refresh to sysinfo frame

- Fix missing inspector items when spread over more than one line

- Don’t add type hinting quotes on strings in CSV export


## 3.1.12

- Upgrade neo4j-driver to 1.6.1


## 3.1.10

- Show more information on operators in plan output

- Fix docs links in sidebar to point to the connected version


## 3.1.9

- Upgrade neo4j-driver to 1.6.0

- Render new types correctly in visualization


## 3.1.8

- Add page cache hit ratio to :sysinfo frame

- Make every type of Bolt transactions use web workers

- Display driver result summary in code view

- Display more store sizes if they exist (Neo4j > 3.2)

- Fix Cypher warning position in Warnings View

- Support new Neo4j types (Neo4j 3.4)

- Add new param syntax to evaluate against the server


## 3.1.7

- Fix for clearing local data when not signed in to browser sync

- Fix memory leak in background job


## 3.1.5

- Sync styling with Browser sync

- Disable editor highlighting with config option

- Add more detailed error messages for known Browser/OS issues

- Use latest released neo4j-driver

- Fix issue of some queries getting stuck because of the shape of the result

- Update :sysinfo to display 'Store sizes' jmx values


## 3.1.4

- Fix issue where mapping cypher result to vis would break the app


## 3.1.3

- Enable thread to execute cypher on (web worker)


## 3.1.1

- Show Browser Sync banner when not accepted terms yet


## 3.1.0

- Remove escaping of characters in tables views

- Add visual feedback when adding new favourite, and enter 'edit favourite' mode.

- Integrate with desktop API


## 3.0.11

- Fix setting initial password over TLS when encryption is required

- In query plan: show signature of the procedure that got called

- Autologin to Browser Sync and obey server config `browser.allow_outgoing_connections`

- In query plan: show the label that has been scanned

- Fix viz bug where boolean captions didn't show up on graph elements

- Add 3rd party LICENSES.txt and NOTICE.txt


## 3.0.8

- Fix various bugs in editor Cypher parsing

- Fix Browser not being able to run cypher queries when using TLS and self signed certs


## 3.0.7

- Fix null not rendering in table view results

- Fix generated query for sidebar meta items named ‘*’

- Update neo4j-driver to 1.4.0


## 3.0.6

- Fix display of zero length paths

- Fix expand/collapse of plan results in all levels

- Fix display of Neo4j integers in Cypher result frames

- Fix cypher result exports

- Use separate thread for running cypher queries

- Fix x overflow in frames with %-width in IE 11

- Add ability to download a query plan as png

- Sort keys when inspecting nodes


## 3.0.5

- Add dark theme

- Add cluster role, db filename and total store size to sidebar

- Introduce fetching client configuration from a remote JSON file

- Only display truthy connection data in the browser title

- Fix sluggish experience when having hundreds of thousands meta items

- Add support for setting browser `:config` with objects

- Fix app break when no events in UDC state

- Save/Edit favorite in editor

- Bring back `:style` command

- Honor url whitelist when fetching remote grass files

- Fixes mapping issue when using :sysinfo with HA

- Don't add repeated executed commands to history


## 3.0.4

- Parse server config duration strings correctly


## 3.0.2

- Define URL to connect to with URL param 'connectURL'

- Fix slow loading of user and system info in database drawer

- Fix editor error when writing Cypher LOAD CSV or referencing non existing indexes

- Read and act on server config retain_connection_credentials

- Fix failure to parse server config browser.remote_content_hostname_whitelist

- Make the Browser commands case insensitive

- Fix missing scrollbars in left drawer in some web browsers

- Style table view and just show relevant information

- Backtick meta items in auto generated queries from drawer

- Fix login for restricted users

- Fix broken elapsed time in :queries frame

- Present total db hits and time stats in PROFILE View

- Bring back `:server status` command.

- Escape backticks in meta item queries

- Fix for sensitive dropdown menu closing too easy

- Fix indicator being at start of line in error messages

- Update document title with connected username and host

- Listen for config maxFrames and enforce that limit in stream

- Add support for handling multiple commands from browser.post_connect_cmd

- Limit number of meta items shown in db drawer

- Try to fetch guide remotely if not found locally

- Add slider to text view statusbar

- Fix unstable guide pagination

- Fix :help input with space

- Fix for collected graph items now showing up in viz

- Fix missing auth headers on local `:GET`, `:POST` etc command requests

- Fix cursor sometimes resetting to start position

