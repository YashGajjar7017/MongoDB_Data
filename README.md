<H1>MongoDB Commands</H1>


```

1. cd mongodump --uri="mongodb+srv://yashacker:Iamyash@reactdb.d04du.mongodb.net/?appName=ReactDB" --out="MongDB\_Data"
 ->  The filename, directory name, or volume label syntax is incorrect.
2. cd mongodump --uri="mongodb+srv://yashacker:Iamyash@reactdb.d04du.mongodb.net/?appName=ReactDB" --out="./MongDB\_Data"

&#x20;   -> The filename, directory name, or volume label syntax is incorrect.

3\. mongodump --uri="mongodb+srv://yashacker:Iamyash@reactdb.d04du.mongodb.net/?appName=ReactDB" --out="./MongDB\_Data"

&#x20;  -> 'mongodump' is not recognized as an internal or external command, operable program or batch file.

4\. cd C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin



5\. C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>mongodump --      uri="mongodb+srv://yashacker:Iamyash@reactdb.d04du.mongodb.net/?appName=ReactDB" --out="./MongDB\_Data"


2026-06-30T12:35:15.568+0530    writing `sample\_training.grades` to `MongDB\_Data\\sample\_training\\grades.bson`

2026-06-30T12:35:15.569+0530    writing `sample\_training.inspections` to `MongDB\_Data\\sample\_training\\inspections.bson`

2026-06-30T12:35:15.569+0530    writing `sample\_training.routes` to `MongDB\_Data\\sample\_training\\routes.bson`

2026-06-30T12:35:15.569+0530    writing `sample\_mflix.comments` to `MongDB\_Data\\sample\_mflix\\comments.bson`

2026-06-30T12:35:15.890+0530    \[........................]       sample\_training.grades  101/100000  (0.1%)

2026-06-30T12:35:15.890+0530    \[........................]        sample\_mflix.comments   101/41079  (0.2%)

2026-06-30T12:35:15.890+0530    \[........................]       sample\_training.routes   101/66985  (0.2%)

2026-06-30T12:35:15.890+0530    \[........................]  sample\_training.inspections   101/80047  (0.1%)

2026-06-30T12:35:15.890+0530

2026-06-30T12:35:18.890+0530    \[........................]       sample\_training.grades  101/100000  (0.1%)

2026-06-30T12:35:18.890+0530    \[........................]        sample\_mflix.comments   101/41079  (0.2%)

2026-06-30T12:35:18.890+0530    \[........................]       sample\_training.routes   101/66985  (0.2%)

2026-06-30T12:35:18.890+0530    \[........................]  sample\_training.inspections   101/80047  (0.1%)

2026-06-30T12:35:18.890+0530

2026-06-30T12:35:19.037+0530    \[########################]  sample\_mflix.comments  41079/41079  (100.0%)

2026-06-30T12:35:19.037+0530    done dumping `sample\_mflix.comments` (41079 documents)

2026-06-30T12:35:19.037+0530    writing `sample\_training.zips` to `MongDB\_Data\\sample\_training\\zips.bson`

2026-06-30T12:35:19.988+0530    done dumping `sample\_training.zips` (29470 documents)

2026-06-30T12:35:19.988+0530    writing `sample\_restaurants.restaurants` to `MongDB\_Data\\sample\_restaurants\\restaurants.bson`

2026-06-30T12:35:21.890+0530    \[........................]          sample\_training.grades  101/100000  (0.1%)

2026-06-30T12:35:21.890+0530    \[........................]          sample\_training.routes   101/66985  (0.2%)

2026-06-30T12:35:21.890+0530    \[........................]     sample\_training.inspections   101/80047  (0.1%)

2026-06-30T12:35:21.890+0530    \[........................]  sample\_restaurants.restaurants   101/25359  (0.4%)

2026-06-30T12:35:21.890+0530

2026-06-30T12:35:22.805+0530    \[########################]  sample\_training.routes  66985/66985  (100.0%)

2026-06-30T12:35:22.806+0530    done dumping `sample\_training.routes` (66985 documents)

2026-06-30T12:35:22.806+0530    writing `sample\_mflix.movies` to `MongDB\_Data\\sample\_mflix\\movies.bson`

2026-06-30T12:35:24.449+0530    \[########################]  sample\_restaurants.restaurants  25359/25359  (100.0%)

2026-06-30T12:35:24.449+0530    done dumping `sample\_restaurants.restaurants` (25359 documents)

2026-06-30T12:35:24.449+0530    writing `sample\_geospatial.shipwrecks` to `MongDB\_Data\\sample\_geospatial\\shipwrecks.bson`

2026-06-30T12:35:24.890+0530    \[........................]        sample\_training.grades   101/100000   (0.1%)

2026-06-30T12:35:24.890+0530    \[#################.......]   sample\_training.inspections  59250/80047  (74.0%)

2026-06-30T12:35:24.890+0530    \[........................]           sample\_mflix.movies    101/21349   (0.5%)

2026-06-30T12:35:24.890+0530    \[........................]  sample\_geospatial.shipwrecks    101/11095   (0.9%)

2026-06-30T12:35:24.890+0530

2026-06-30T12:35:25.961+0530    \[########################]  sample\_geospatial.shipwrecks  11095/11095  (100.0%)

2026-06-30T12:35:25.962+0530    done dumping `sample\_geospatial.shipwrecks` (11095 documents)

2026-06-30T12:35:25.962+0530    writing `sample\_training.trips` to `MongDB\_Data\\sample\_training\\trips.bson`

2026-06-30T12:35:26.598+0530    \[########################]  sample\_training.inspections  80047/80047  (100.0%)

2026-06-30T12:35:26.598+0530    done dumping `sample\_training.inspections` (80047 documents)

2026-06-30T12:35:26.598+0530    writing `sample\_weatherdata.data` to `MongDB\_Data\\sample\_weatherdata\\data.bson`

2026-06-30T12:35:27.423+0530    done dumping `sample\_training.trips` (10000 documents)

2026-06-30T12:35:27.423+0530    writing `sample\_training.companies` to `MongDB\_Data\\sample\_training\\companies.bson`

2026-06-30T12:35:27.890+0530    \[################........]     sample\_training.grades  70052/100000  (70.1%)

2026-06-30T12:35:27.890+0530    \[###########.............]        sample\_mflix.movies   10509/21349  (49.2%)

2026-06-30T12:35:27.890+0530    \[........................]    sample\_weatherdata.data     101/10000   (1.0%)

2026-06-30T12:35:27.890+0530    \[........................]  sample\_training.companies      101/9500   (1.1%)

2026-06-30T12:35:27.890+0530

2026-06-30T12:35:30.890+0530    \[################........]     sample\_training.grades  70052/100000  (70.1%)

2026-06-30T12:35:30.890+0530    \[###########.............]        sample\_mflix.movies   10509/21349  (49.2%)

2026-06-30T12:35:30.890+0530    \[........................]    sample\_weatherdata.data     101/10000   (1.0%)

2026-06-30T12:35:30.890+0530    \[........................]  sample\_training.companies      101/9500   (1.1%)

2026-06-30T12:35:30.890+0530

2026-06-30T12:35:31.453+0530    \[########################]  sample\_weatherdata.data  10000/10000  (100.0%)

2026-06-30T12:35:31.454+0530    done dumping `sample\_weatherdata.data` (10000 documents)

2026-06-30T12:35:31.454+0530    writing `sample\_airbnb.listingsAndReviews` to `MongDB\_Data\\sample\_airbnb\\listingsAndReviews.bson`

2026-06-30T12:35:31.562+0530    \[########################]  sample\_training.grades  100000/100000  (100.0%)

2026-06-30T12:35:31.562+0530    done dumping `sample\_training.grades` (100000 documents)

2026-06-30T12:35:31.562+0530    writing `sample\_supplies.sales` to `MongDB\_Data\\sample\_supplies\\sales.bson`

2026-06-30T12:35:32.922+0530    \[########################]  sample\_mflix.movies  21349/21349  (100.0%)

2026-06-30T12:35:32.922+0530    done dumping `sample\_mflix.movies` (21349 documents)

2026-06-30T12:35:32.922+0530    writing `sample\_mflix.embedded\_movies` to `MongDB\_Data\\sample\_mflix\\embedded\_movies.bson`

2026-06-30T12:35:33.294+0530    done dumping `sample\_supplies.sales` (5000 documents)

2026-06-30T12:35:33.294+0530    writing `sample\_analytics.transactions` to `MongDB\_Data\\sample\_analytics\\transactions.bson`

2026-06-30T12:35:33.890+0530    \[........................]         sample\_training.companies  101/9500  (1.1%)

2026-06-30T12:35:33.890+0530    \[........................]  sample\_airbnb.listingsAndReviews  101/5555  (1.8%)

2026-06-30T12:35:33.890+0530    \[........................]      sample\_mflix.embedded\_movies  101/3483  (2.9%)

2026-06-30T12:35:33.890+0530    \[#.......................]     sample\_analytics.transactions  101/1746  (5.8%)

2026-06-30T12:35:33.890+0530

2026-06-30T12:35:36.890+0530    \[##########..............]         sample\_training.companies  4100/9500  (43.2%)

2026-06-30T12:35:36.890+0530    \[###.....................]  sample\_airbnb.listingsAndReviews   865/5555  (15.6%)

2026-06-30T12:35:36.890+0530    \[........................]      sample\_mflix.embedded\_movies   101/3483   (2.9%)

2026-06-30T12:35:36.890+0530    \[#.......................]     sample\_analytics.transactions   101/1746   (5.8%)

2026-06-30T12:35:36.890+0530

2026-06-30T12:35:39.890+0530    \[##########..............]         sample\_training.companies  4100/9500  (43.2%)

2026-06-30T12:35:39.890+0530    \[###.....................]  sample\_airbnb.listingsAndReviews   865/5555  (15.6%)

2026-06-30T12:35:39.890+0530    \[######..................]      sample\_mflix.embedded\_movies   871/3483  (25.0%)

2026-06-30T12:35:39.890+0530    \[#.......................]     sample\_analytics.transactions   101/1746   (5.8%)

2026-06-30T12:35:39.890+0530

2026-06-30T12:35:41.044+0530    \[########################]  sample\_training.companies  9500/9500  (100.0%)

2026-06-30T12:35:41.044+0530    done dumping `sample\_training.companies` (9500 documents)

2026-06-30T12:35:41.044+0530    writing `sample\_analytics.accounts` to `MongDB\_Data\\sample\_analytics\\accounts.bson`

2026-06-30T12:35:41.152+0530    \[########################]  sample\_analytics.transactions  1746/1746  (100.0%)

2026-06-30T12:35:41.152+0530    done dumping `sample\_analytics.transactions` (1746 documents)

2026-06-30T12:35:41.152+0530    writing `sample\_mflix.theaters` to `MongDB\_Data\\sample\_mflix\\theaters.bson`

2026-06-30T12:35:41.210+0530    done dumping `sample\_analytics.accounts` (1746 documents)

2026-06-30T12:35:41.210+0530    writing `sample\_analytics.customers` to `MongDB\_Data\\sample\_analytics\\customers.bson`

2026-06-30T12:35:41.400+0530    done dumping `sample\_mflix.theaters` (1564 documents)

2026-06-30T12:35:41.400+0530    writing `sample\_training.posts` to `MongDB\_Data\\sample\_training\\posts.bson`

2026-06-30T12:35:41.425+0530    done dumping `sample\_analytics.customers` (500 documents)

2026-06-30T12:35:41.425+0530    writing `sample\_restaurants.neighborhoods` to `MongDB\_Data\\sample\_restaurants\\neighborhoods.bson`

2026-06-30T12:35:42.833+0530    done dumping `sample\_restaurants.neighborhoods` (195 documents)

2026-06-30T12:35:42.833+0530    writing `sample\_mflix.users` to `MongDB\_Data\\sample\_mflix\\users.bson`

2026-06-30T12:35:42.890+0530    \[#######.................]  sample\_airbnb.listingsAndReviews  1701/5555  (30.6%)

2026-06-30T12:35:42.890+0530    \[######..................]      sample\_mflix.embedded\_movies   871/3483  (25.0%)

2026-06-30T12:35:42.890+0530    \[........................]             sample\_training.posts      0/500   (0.0%)

2026-06-30T12:35:42.890+0530

2026-06-30T12:35:43.086+0530    done dumping `sample\_mflix.users` (185 documents)

2026-06-30T12:35:43.086+0530    writing `ReactDB.logins` to `MongDB\_Data\\ReactDB\\logins.bson`

2026-06-30T12:35:43.231+0530    done dumping `ReactDB.logins` (59 documents)

2026-06-30T12:35:43.231+0530    writing `spark\_test.bookings` to `MongDB\_Data\\spark\_test\\bookings.bson`

2026-06-30T12:35:43.390+0530    done dumping `spark\_test.bookings` (20 documents)

2026-06-30T12:35:43.390+0530    writing `ReactDB.usersignups` to `MongDB\_Data\\ReactDB\\usersignups.bson`

2026-06-30T12:35:43.561+0530    done dumping `ReactDB.usersignups` (9 documents)

2026-06-30T12:35:43.561+0530    writing `ReactDB.users` to `MongDB\_Data\\ReactDB\\users.bson`

2026-06-30T12:35:43.708+0530    done dumping `ReactDB.users` (9 documents)

2026-06-30T12:35:43.708+0530    writing `sample\_guides.planets` to `MongDB\_Data\\sample\_guides\\planets.bson`

2026-06-30T12:35:43.862+0530    done dumping `sample\_guides.planets` (8 documents)

2026-06-30T12:35:43.862+0530    writing `spark\_test.users` to `MongDB\_Data\\spark\_test\\users.bson`

2026-06-30T12:35:44.025+0530    done dumping `spark\_test.users` (7 documents)

2026-06-30T12:35:44.025+0530    writing `spark\_test.payments` to `MongDB\_Data\\spark\_test\\payments.bson`

2026-06-30T12:35:44.162+0530    done dumping `spark\_test.payments` (6 documents)

2026-06-30T12:35:44.162+0530    writing `ReactDB.userlogins` to `MongDB\_Data\\ReactDB\\userlogins.bson`

2026-06-30T12:35:44.273+0530    done dumping `ReactDB.userlogins` (6 documents)

2026-06-30T12:35:44.273+0530    writing `spark\_test.services` to `MongDB\_Data\\spark\_test\\services.bson`

2026-06-30T12:35:44.403+0530    done dumping `spark\_test.services` (5 documents)

2026-06-30T12:35:44.403+0530    writing `ReactDB.signups` to `MongDB\_Data\\ReactDB\\signups.bson`

2026-06-30T12:35:44.518+0530    done dumping `ReactDB.signups` (2 documents)

2026-06-30T12:35:44.518+0530    writing `node\_compiler\_db.users` to `MongDB\_Data\\node\_compiler\_db\\users.bson`

2026-06-30T12:35:44.649+0530    done dumping `node\_compiler\_db.users` (1 document)

2026-06-30T12:35:44.649+0530    writing `test.users` to `MongDB\_Data\\test\\users.bson`

2026-06-30T12:35:44.714+0530    done dumping `test.users` (1 document)

2026-06-30T12:35:44.714+0530    writing `sample\_mflix.sessions` to `MongDB\_Data\\sample\_mflix\\sessions.bson`

2026-06-30T12:35:44.796+0530    done dumping `sample\_mflix.sessions` (1 document)

2026-06-30T12:35:44.796+0530    writing `ReactDB.sessiontrackings` to `MongDB\_Data\\ReactDB\\sessiontrackings.bson`

2026-06-30T12:35:44.944+0530    done dumping `ReactDB.sessiontrackings` (0 documents)

2026-06-30T12:35:44.944+0530    writing `test.classrooms` to `MongDB\_Data\\test\\classrooms.bson`

2026-06-30T12:35:45.027+0530    done dumping `test.classrooms` (0 documents)

2026-06-30T12:35:45.027+0530    writing `ReactDB.otps` to `MongDB\_Data\\ReactDB\\otps.bson`

2026-06-30T12:35:45.155+0530    done dumping `ReactDB.otps` (0 documents)

2026-06-30T12:35:45.155+0530    writing `ReactDB.appmodes` to `MongDB\_Data\\ReactDB\\appmodes.bson`

2026-06-30T12:35:45.265+0530    done dumping `ReactDB.appmodes` (0 documents)

2026-06-30T12:35:45.265+0530    writing `ReactDB.classrooms` to `MongDB\_Data\\ReactDB\\classrooms.bson`

2026-06-30T12:35:45.398+0530    done dumping `ReactDB.classrooms` (0 documents)

2026-06-30T12:35:45.398+0530    writing `DeployGen.DeployGen\_1` to `MongDB\_Data\\DeployGen\\DeployGen\_1.bson`

2026-06-30T12:35:45.565+0530    done dumping `DeployGen.DeployGen\_1` (0 documents)

2026-06-30T12:35:45.565+0530    writing `ReactDB.userbehavioranalytics` to `MongDB\_Data\\ReactDB\\userbehavioranalytics.bson`

2026-06-30T12:35:45.733+0530    done dumping `ReactDB.userbehavioranalytics` (0 documents)

2026-06-30T12:35:45.733+0530    writing `ReactDB.sessions` to `MongDB\_Data\\ReactDB\\sessions.bson`

2026-06-30T12:35:45.890+0530    \[############............]  sample\_airbnb.listingsAndReviews  2977/5555  (53.6%)

2026-06-30T12:35:45.890+0530    \[###########.............]      sample\_mflix.embedded\_movies  1636/3483  (47.0%)

2026-06-30T12:35:45.890+0530    \[####....................]             sample\_training.posts    101/500  (20.2%)

2026-06-30T12:35:45.890+0530              ReactDB.sessions                                 0

2026-06-30T12:35:45.890+0530

2026-06-30T12:35:45.901+0530    ReactDB.sessions  0

2026-06-30T12:35:45.901+0530    done dumping `ReactDB.sessions` (0 documents)

2026-06-30T12:35:45.901+0530    writing `test.bookings` to `MongDB\_Data\\test\\bookings.bson`

2026-06-30T12:35:46.075+0530    done dumping `test.bookings` (0 documents)

2026-06-30T12:35:46.075+0530    writing `ReactDB.trainingjobs` to `MongDB\_Data\\ReactDB\\trainingjobs.bson`

2026-06-30T12:35:46.253+0530    done dumping `ReactDB.trainingjobs` (0 documents)

2026-06-30T12:35:46.253+0530    writing `test.payments` to `MongDB\_Data\\test\\payments.bson`

2026-06-30T12:35:46.428+0530    done dumping `test.payments` (0 documents)

2026-06-30T12:35:46.428+0530    writing `test.userlogins` to `MongDB\_Data\\test\\userlogins.bson`

2026-06-30T12:35:46.605+0530    done dumping `test.userlogins` (0 documents)

2026-06-30T12:35:46.605+0530    writing `test.calendarevents` to `MongDB\_Data\\test\\calendarevents.bson`

2026-06-30T12:35:46.610+0530    \[########################]  sample\_training.posts  500/500  (100.0%)

2026-06-30T12:35:46.610+0530    done dumping `sample\_training.posts` (500 documents)

2026-06-30T12:35:46.610+0530    writing `test.services` to `MongDB\_Data\\test\\services.bson`

2026-06-30T12:35:46.727+0530    done dumping `test.services` (0 documents)

2026-06-30T12:35:46.727+0530    writing `ReactDB.securitykeys` to `MongDB\_Data\\ReactDB\\securitykeys.bson`

2026-06-30T12:35:46.736+0530    done dumping `test.calendarevents` (0 documents)

2026-06-30T12:35:46.736+0530    writing `test.usersignups` to `MongDB\_Data\\test\\usersignups.bson`

2026-06-30T12:35:46.842+0530    done dumping `ReactDB.securitykeys` (0 documents)

2026-06-30T12:35:46.842+0530    writing `test.sessions` to `MongDB\_Data\\test\\sessions.bson`

2026-06-30T12:35:46.867+0530    done dumping `test.usersignups` (0 documents)

2026-06-30T12:35:46.867+0530    writing `undefined.users` to `MongDB\_Data\\undefined\\users.bson`

2026-06-30T12:35:46.960+0530    done dumping `test.sessions` (0 documents)

2026-06-30T12:35:46.996+0530    done dumping `undefined.users` (0 documents)

2026-06-30T12:35:48.890+0530    \[###################.....]  sample\_airbnb.listingsAndReviews  4585/5555  (82.5%)

2026-06-30T12:35:48.890+0530    \[################........]      sample\_mflix.embedded\_movies  2404/3483  (69.0%)

2026-06-30T12:35:48.890+0530

2026-06-30T12:35:51.890+0530    \[######################..]  sample\_airbnb.listingsAndReviews  5205/5555  (93.7%)

2026-06-30T12:35:51.890+0530    \[################........]      sample\_mflix.embedded\_movies  2404/3483  (69.0%)

2026-06-30T12:35:51.890+0530

2026-06-30T12:35:52.712+0530    \[########################]  sample\_airbnb.listingsAndReviews  5555/5555  (100.0%)

2026-06-30T12:35:52.712+0530    done dumping `sample\_airbnb.listingsAndReviews` (5555 documents)

2026-06-30T12:35:53.218+0530    \[########################]  sample\_mflix.embedded\_movies  3483/3483  (100.0%)

2026-06-30T12:35:53.218+0530    done dumping `sample\_mflix.embedded\_movies` (3483 documents)

```
-------------------------------------------------------------------------------------------------------------------------
```

C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>mongoexport --uri="mongodb+srv://yashacker:Iamyash@reactdb.d04du.mongodb.net/ReactDB" --collection="your\_collection\_name" --out="./MongDB\_Data/data.json"

2026-06-30T12:42:41.089+0530    connected to: mongodb+srv://\[\*\*REDACTED\*\*]@reactdb.d04du.mongodb.net/ReactDB

2026-06-30T12:42:41.152+0530    exported 0 records



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>mongoexport --uri="mongodb+srv://yashacker:Iamyash@reactdb.d04du.mongodb.net/ReactDB" --collection="ReactDB" --out="./MongDB\_Data/data.json"

2026-06-30T12:43:23.256+0530    connected to: mongodb+srv://\[\*\*REDACTED\*\*]@reactdb.d04du.mongodb.net/ReactDB

2026-06-30T12:43:23.332+0530    exported 0 records



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>mongoexport --uri="mongodb+srv://yashacker:Iamyash@reactdb.d04du.mongodb.net/ReactDB" --collection="./MongDB\_Data/ReactDB/" --out="./MongDB\_Data/data.json"

2026-06-30T12:43:55.026+0530    connected to: mongodb+srv://\[\*\*REDACTED\*\*]@reactdb.d04du.mongodb.net/ReactDB

2026-06-30T12:43:55.247+0530    Failed: (InvalidNamespace) Collection names cannot start with '.': ./MongDB\_Data/ReactDB/



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>mongoexport --uri="mongodb+srv://yashacker:Iamyash@reactdb.d04du.mongodb.net/ReactDB" --collection="ReactDB" --out="./MongDB\_Data/data.json"

2026-06-30T12:44:09.823+0530    connected to: mongodb+srv://\[\*\*REDACTED\*\*]@reactdb.d04du.mongodb.net/ReactDB

2026-06-30T12:44:09.895+0530    exported 0 records



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>mongoexport --uri="mongodb+srv://yashacker:Iamyash@reactdb.d04du.mongodb.net/ReactDB" --collection="users" --out="./MongDB\_Data/users.json"

2026-06-30T12:45:13.447+0530    connected to: mongodb+srv://\[\*\*REDACTED\*\*]@reactdb.d04du.mongodb.net/ReactDB

2026-06-30T12:45:13.568+0530    exported 9 records



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>mongoexport --uri="mongodb+srv://yashacker:Iamyash@reactdb.d04du.mongodb.net/ReactDB" --collection="ReactDB" --out="C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin\\JsonData/users.json"

2026-06-30T12:51:25.922+0530    connected to: mongodb+srv://\[\*\*REDACTED\*\*]@reactdb.d04du.mongodb.net/ReactDB

2026-06-30T12:51:25.996+0530    exported 0 records



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>git init

hint: Using 'master' as the name for the initial branch. This default branch name

hint: is subject to change. To configure the initial branch name to use in all

hint: of your new repositories, which will suppress this warning, call:

hint:

hint:   git config --global init.defaultBranch <name>

hint:

hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and

hint: 'development'. The just-created branch can be renamed via this command:

hint:

hint:   git branch -m <name>

Initialized empty Git repository in C:/Users/Admin/Downloads/mongodb-database-tools-windows-x86\_64-100.17.0/mongodb-database-tools-windows-x86\_64-100.17.0/bin/.git/



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>git add .

warning: in the working copy of 'MongDB\_Data/users.json', LF will be replaced by CRLF the next time Git touches it



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>git commit -m "first commit"

\[master (root-commit) 4b32681] first commit

&#x20;116 files changed, 62 insertions(+)

&#x20;create mode 100644 JsonData/users.json

&#x20;create mode 100644 MongDB\_Data/DeployGen/DeployGen\_1.bson

&#x20;create mode 100644 MongDB\_Data/DeployGen/DeployGen\_1.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/appmodes.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/appmodes.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/classrooms.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/classrooms.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/logins.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/logins.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/otps.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/otps.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/securitykeys.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/securitykeys.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/sessions.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/sessions.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/sessiontrackings.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/sessiontrackings.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/signups.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/signups.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/trainingjobs.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/trainingjobs.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/userbehavioranalytics.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/userbehavioranalytics.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/userlogins.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/userlogins.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/users.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/users.metadata.json

&#x20;create mode 100644 MongDB\_Data/ReactDB/usersignups.bson

&#x20;create mode 100644 MongDB\_Data/ReactDB/usersignups.metadata.json

&#x20;create mode 100644 MongDB\_Data/data.json

&#x20;create mode 100644 MongDB\_Data/node\_compiler\_db/users.bson

&#x20;create mode 100644 MongDB\_Data/node\_compiler\_db/users.metadata.json

&#x20;create mode 100644 MongDB\_Data/prelude.json

&#x20;create mode 100644 MongDB\_Data/sample\_airbnb/listingsAndReviews.bson

&#x20;create mode 100644 MongDB\_Data/sample\_airbnb/listingsAndReviews.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_analytics/accounts.bson

&#x20;create mode 100644 MongDB\_Data/sample\_analytics/accounts.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_analytics/customers.bson

&#x20;create mode 100644 MongDB\_Data/sample\_analytics/customers.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_analytics/transactions.bson

&#x20;create mode 100644 MongDB\_Data/sample\_analytics/transactions.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_geospatial/shipwrecks.bson

&#x20;create mode 100644 MongDB\_Data/sample\_geospatial/shipwrecks.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_guides/planets.bson

&#x20;create mode 100644 MongDB\_Data/sample\_guides/planets.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_mflix/comments.bson

&#x20;create mode 100644 MongDB\_Data/sample\_mflix/comments.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_mflix/embedded\_movies.bson

&#x20;create mode 100644 MongDB\_Data/sample\_mflix/embedded\_movies.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_mflix/movies.bson

&#x20;create mode 100644 MongDB\_Data/sample\_mflix/movies.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_mflix/sessions.bson

&#x20;create mode 100644 MongDB\_Data/sample\_mflix/sessions.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_mflix/theaters.bson

&#x20;create mode 100644 MongDB\_Data/sample\_mflix/theaters.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_mflix/users.bson

&#x20;create mode 100644 MongDB\_Data/sample\_mflix/users.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_restaurants/neighborhoods.bson

&#x20;create mode 100644 MongDB\_Data/sample\_restaurants/neighborhoods.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_restaurants/restaurants.bson

&#x20;create mode 100644 MongDB\_Data/sample\_restaurants/restaurants.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_supplies/sales.bson

&#x20;create mode 100644 MongDB\_Data/sample\_supplies/sales.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_training/companies.bson

&#x20;create mode 100644 MongDB\_Data/sample\_training/companies.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_training/grades.bson

&#x20;create mode 100644 MongDB\_Data/sample\_training/grades.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_training/inspections.bson

&#x20;create mode 100644 MongDB\_Data/sample\_training/inspections.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_training/posts.bson

&#x20;create mode 100644 MongDB\_Data/sample\_training/posts.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_training/routes.bson

&#x20;create mode 100644 MongDB\_Data/sample\_training/routes.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_training/trips.bson

&#x20;create mode 100644 MongDB\_Data/sample\_training/trips.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_training/zips.bson

&#x20;create mode 100644 MongDB\_Data/sample\_training/zips.metadata.json

&#x20;create mode 100644 MongDB\_Data/sample\_weatherdata/data.bson

&#x20;create mode 100644 MongDB\_Data/sample\_weatherdata/data.metadata.json

&#x20;create mode 100644 MongDB\_Data/spark\_test/bookings.bson

&#x20;create mode 100644 MongDB\_Data/spark\_test/bookings.metadata.json

&#x20;create mode 100644 MongDB\_Data/spark\_test/payments.bson

&#x20;create mode 100644 MongDB\_Data/spark\_test/payments.metadata.json

&#x20;create mode 100644 MongDB\_Data/spark\_test/services.bson

&#x20;create mode 100644 MongDB\_Data/spark\_test/services.metadata.json

&#x20;create mode 100644 MongDB\_Data/spark\_test/users.bson

&#x20;create mode 100644 MongDB\_Data/spark\_test/users.metadata.json

&#x20;create mode 100644 MongDB\_Data/test/bookings.bson

&#x20;create mode 100644 MongDB\_Data/test/bookings.metadata.json

&#x20;create mode 100644 MongDB\_Data/test/calendarevents.bson

&#x20;create mode 100644 MongDB\_Data/test/calendarevents.metadata.json

&#x20;create mode 100644 MongDB\_Data/test/classrooms.bson

&#x20;create mode 100644 MongDB\_Data/test/classrooms.metadata.json

&#x20;create mode 100644 MongDB\_Data/test/payments.bson

&#x20;create mode 100644 MongDB\_Data/test/payments.metadata.json

&#x20;create mode 100644 MongDB\_Data/test/services.bson

&#x20;create mode 100644 MongDB\_Data/test/services.metadata.json

&#x20;create mode 100644 MongDB\_Data/test/sessions.bson

&#x20;create mode 100644 MongDB\_Data/test/sessions.metadata.json

&#x20;create mode 100644 MongDB\_Data/test/userlogins.bson

&#x20;create mode 100644 MongDB\_Data/test/userlogins.metadata.json

&#x20;create mode 100644 MongDB\_Data/test/users.bson

&#x20;create mode 100644 MongDB\_Data/test/users.metadata.json

&#x20;create mode 100644 MongDB\_Data/test/usersignups.bson

&#x20;create mode 100644 MongDB\_Data/test/usersignups.metadata.json

&#x20;create mode 100644 MongDB\_Data/undefined/users.bson

&#x20;create mode 100644 MongDB\_Data/undefined/users.metadata.json

&#x20;create mode 100644 MongDB\_Data/users.json

&#x20;create mode 100644 bsondump.exe

&#x20;create mode 100644 mongodump.exe

&#x20;create mode 100644 mongoexport.exe

&#x20;create mode 100644 mongofiles.exe

&#x20;create mode 100644 mongoimport.exe

&#x20;create mode 100644 mongorestore.exe

&#x20;create mode 100644 mongostat.exe

&#x20;create mode 100644 mongotop.exe



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>git branch -M main



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>git remote add origin https://github.com/YashGajjar7017/MongoDB\_Data.git



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>git push -u origin main

Enumerating objects: 116, done.

Counting objects: 100% (116/116), done.

Delta compression using up to 10 threads

Compressing objects: 100% (114/114), done.

Writing objects: 100% (116/116), 140.58 MiB | 5.67 MiB/s, done.

Total 116 (delta 28), reused 0 (delta 0), pack-reused 0 (from 0)

remote: Resolving deltas: 100% (28/28), done.

remote: warning: See https://gh.io/lfs for more information.

remote: warning: File MongDB\_Data/sample\_airbnb/listingsAndReviews.bson is 89.99 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB

remote: warning: File MongDB\_Data/sample\_mflix/embedded\_movies.bson is 71.90 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB

remote: warning: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.

To https://github.com/YashGajjar7017/MongoDB\_Data.git

&#x20;\* \[new branch]      main -> main

branch 'main' set up to track 'origin/main'.



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>git lfs install

Updated Git hooks.

Git LFS initialized.



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>git lfs track "\*"

Tracking "\*"



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>git lfs migrate import --include="\*"

migrate: override changes in your working copy?  All uncommitted changes will be lost! \[y/N] y

migrate: changes in your working copy will be overridden ...

migrate: Fetching remote refs: ..., done.

migrate: Sorting commits: ..., done.

migrate: Rewriting commits: 100% (0/0), done.

migrate: Updating refs: ..., done.

migrate: checkout: ..., done.



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>git push origin main --force

Everything up-to-date



C:\\Users\\Admin\\Downloads\\mongodb-database-tools-windows-x86\_64-100.17.0\\mongodb-database-tools-windows-x86\_64-100.17.0\\bin>git push origin main --force

```
Data : 30-6-2026 DB\_Name : ReactDB

