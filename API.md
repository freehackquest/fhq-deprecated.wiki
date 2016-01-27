#Statistics
Methods for work with statistics
## Answer List

 Method will be returned answer list for monitoring by users


This function access admin only


URL: http://freehackquest.com/api/statistics/answerlist.php

Input params

 * gamename - (string) filter by gamename or empty
 * token - (guid) secret token
 * questid - (string) filter by questid or empty
 * gameid - (string) filter by game id or empty
 * onpage - (integer) records on page - need for pagging
 * page - (integer) number of page - need for pagging
 * table - (string) (active or backup)
 * questname - (string) filter by questname or empty
 * user - (string) filter by user nick or email or empty
 * passed - (string) filter by passed or empty
 * userid - (string) filter by user id or empty
 * questsubject - (string) filter by questsubject or empty

Errors
 * Error 1068 access denie. you must be admin.
 * Error 1074 Errors in database
 * Error 1075 Errors in database
 * Error 1072 parameter "page" must be numeric
 * Error 1073 parameter "onpage" must be numeric
 * Error 1071 parameter "table" must be "active" or "backup"

## Statistics List

 Method will be returned statistics info


This function access all


URL: http://freehackquest.com/api/statistics/list.php

Input params

 * questname - (string) search by name or substring from quest name
 * questid - (integer) quest id
 * onpage - (integer) records on page - need for pagging
 * page - (integer) number of page - need for pagging
 * token - (guid) token
 * questsubject - (string) look in types

Errors
 * Error 1285 parameter "onpage" must be numeric
 * Error 1284 Parameter "page" must be numeric
 * Error 1286 Parameter "questid" must be numeric or empty
 * Error 1078 Errors in database
 * Error 1079 Errors in database
 * Error 1076 "Parameter gameid must be not 0."
 * Error 1077 Parameter "gameid" must be numeric
 * Error 1330 Parameter "gameid" does not found
 * Error 1102 Errors in database

## Skills List

 Method will be returned skill list


This function access all


URL: http://freehackquest.com/api/statistics/skills.php

Input params

 * token - (string) token
 * onpage - (integer) records on page - need for pagging
 * page - (integer) number of page - need for pagging
 * user - (string) filter by user nick
 * userid - (integer) filter by userid
 * questsubject - (string) look in types

Errors
 * Error 1069 Errors in database
 * Error 1186 parameter "onpage" must be numeric
 * Error 1189 Errors in database
 * Error 1070 Parameter "page" must be numeric
 * Error 1187 Errors in database

## User Answer List

 Method will be returned answer list for current user and questid


This function access authorized users


URL: http://freehackquest.com/api/statistics/user_answers.php

Input params

 * token - (string) token
 * questid - (integer) Identificator of the quest

Errors
 * Error 1087 parameter "questid" must be numeric
 * Error 1086 Not found parameter "questid"
 * Error 1085 $message
 * Error 1084 Errors in database

#Users
Methods for work with users
## Change password

 Method for change password


This function access authorized users


URL: http://freehackquest.com/api/users/change_password.php

Input params

 * new_password_confirm - (string) new password confirm
 * old_password - (string) old password
 * new_password - (string) new password

Errors
 * Error 1021 Problem with set new password
 * Error 1020 Errors in database
 * Error 1022 Errors in database
 * Error 1018 Not found parameter "new_password_confirm"
 * Error 1019 Old password are incorrect
 * Error 1014 New password and New password confirm are not equals
 * Error 1015 "New password" must be more then 3 characters
 * Error 1016 Not found parameter "old_password"
 * Error 1017 Not found parameter "new_password"

## Delete user

 Method for delete user


This function access admin only


URL: http://freehackquest.com/api/users/delete.php

Input params

 * userid - (integer) user id

Errors
 * Error 1147 Errors in database
 * Error 1110 Errors in database
 * Error 1111 Userid did not found
 * Error 1107 access only for admin
 * Error 1108 Not found parameter "userid"
 * Error 1109 userid must be numeric

## Export users

 Method returned link to zip-archive of users


This function access admin only


URL: http://freehackquest.com/api/users/export.php

Input params


Errors
 * Error 1292 Could not create zip-file (Please check access t folder files/dumps/)
 * Error 1293 Could not create zip-file (Please check access t folder files/dumps/)
 * Error 1296 Errors in database
 * Error 1294 This function allowed only for admin
 * Error 1295 Errors in database

## Remove dump of users

 Method will be remove zip-archive


This function access admin only


URL: http://freehackquest.com/api/users/export_remove.php

Input params

 * filename - (string) filename for removing

Errors
 * Error 1298 Parameter filename did not found
 * Error 1299 File did not found
 * Error 1297 This function allowed only for admin

## Get user info

 Method returned user info


This function access admin, tester and authorized user


URL: http://freehackquest.com/api/users/get.php

Input params

 * userid - (integer) user id

Errors
 * Error 1177 Not found parameter userid
 * Error 1184 Errors in database
 * Error 1182 Errors in database
 * Error 1183 Errors in database
 * Error 1181 Parameter userid must be integer

## Users IP-Addresses

 Method returned last 50 ip-addresses for user


This function access admin only


URL: http://freehackquest.com/api/users/get_ips.php

Input params

 * userid - (integer) user id

Errors
 * Error 1143 Access only for admin
 * Error 1146 Errors in database
 * Error 1144 Not found parameter userid
 * Error 1145 incorrect userid

## Create user (by admin)

 Method will be add new user


This function access admin only


URL: http://freehackquest.com/api/users/insert.php

Input params

 * uuid - (guid) uniq identifier
 * email - (string) email
 * password - (string) password
 * logo - (string) link to user logo
 * role - (string) role (user/admin)
 * nick - (string) nick
 * status - (string) status (activated, blocked)

Errors
 * Error 1090 This function allowed only for admin
 * Error 1029 Not found parameter uuid
 * Error 1032 Not found parameter role
 * Error 1033 Not found parameter nick
 * Error 1030 Not found parameter logo
 * Error 1031 Not found parameter email
 * Error 1036 Invalid e-mail address.
 * Error 1037 This e-mail was already registered.
 * Error 1034 Not found parameter password
 * Error 1035 Not found parameter status

## List of users

 Method returned page with users


This function access admin only


URL: http://freehackquest.com/api/users/list.php

Input params

 * status - (string) filter by status (""/"activated"/"blocked")
 * search - (string) filter by email and nick
 * onpage - (integer) users on page
 * page - (integer) current page
 * role - (string) filter by role (""/"user"/"admin")

Errors
 * Error 1091 This function allowed only for admin
 * Error 1092 Errors in database
 * Error 1093 Errors in database

## Update LastEventID

 Method for update user profile


This function access authorized users


URL: http://freehackquest.com/api/users/update_lasteventid.php

Input params

 * id - (integer) Identificator of last event

Errors
 * Error 1204 Errors in database
 * Error 1203 id must be integer
 * Error 1202 Not found parameter "id"

## Update Location

 Method for update user profile


This function access authorized users


URL: http://freehackquest.com/api/users/update_location.php

Input params

 * country - (string) Country
 * university - (string) Univercity
 * city - (string) City

Errors
 * Error 1106 Errors in database
 * Error 1104 Not found parameter "city"
 * Error 1105 Not found parameter "university"
 * Error 1103 Not found parameter "country"

## Update Logo

 Method for update user avatar


This function access admin only


URL: http://freehackquest.com/api/users/update_logo.php

Input params

 * userid - (integer) userid
 * logo - (string) link to logo

Errors
 * Error 1142 Errors in database
 * Error 1139 only for admin
 * Error 1141 Not found parameter "logo"
 * Error 1140 userid must be numeric

## Update User's Nick

 Method for update user avatar


This function access admin, authorized user


URL: http://freehackquest.com/api/users/update_nick.php

Input params

 * userid - (integer) userid
 * nick - (string) new nick

Errors
 * Error 1113 "nick" must be more then 3 characters
 * Error 1112 New nick equal with old nick
 * Error 1115 Not found parameter "nick"
 * Error 1114 Errors in database
 * Error 1117 userid must be numeric '.$userid);
 * Error 1116 you what change nick for another user, it can do only admin '.APISecurity::userid());

## Update User's Password

 Method for update user avatar


This function access admin only


URL: http://freehackquest.com/api/users/update_password.php

Input params

 * password - (string) new password
 * userid - (integer) userid
 * email - (string) user email

Errors
 * Error 1120 only for admin
 * Error 1121 Not found parameter "userid"
 * Error 1122 userid must be numeric
 * Error 1123 Please use another function for change your password
 * Error 1124 Not found parameter "password"
 * Error 1125 Not found parameter "email"
 * Error 1126 "password" must be more then 3 characters
 * Error 1127 Errors in database

## Update User's Role

 Method for update user's role


This function access admin only


URL: http://freehackquest.com/api/users/update_role.php

Input params

 * userid - (integer) userid
 * token - (guid) secret token
 * role - (string) new user role ("user" or "admin" or "tester")

Errors
 * Error 1128 you what change role for another user, it can do only admin
 * Error 1129 userid must be numeric
 * Error 1133 Errors in database
 * Error 1132 "role" must have value from userRoles: "'.implode('", "', $response['data']['possible_roles']).'"
 * Error 1131 Not found parameter "role"
 * Error 1130 you are administrator and you cannot change role for self

## Update User Status

 Method for update user status


This function access admin only


URL: http://freehackquest.com/api/users/update_status.php

Input params

 * userid - (integer) userid
 * status - (string) new user status ("activated" or "blocked")

Errors
 * Error 1138 Errors in database
 * Error 1137 "status" must have value from userStatuses: "'.implode('", "', $response['data']['possible_status']).'"
 * Error 1136 Not found parameter "status"
 * Error 1135 userid must be numeric
 * Error 1134 you want change status for another user, it can do only admin

## Update User Style

 Method for update user status


This function access authorized user


URL: http://freehackquest.com/api/users/update_style.php

Input params

 * style - (string) new user style

Errors
 * Error 1119 Errors in database
 * Error 1118 Not found parameter "style"

## Upload user logo 

 Method for upload user logo (only POST request with file)


This function access admin, authorized user


URL: http://freehackquest.com/api/users/upload_logo.php

Input params

 * userid - (integer) default value: current user
 * file - (file) default value: current user

Errors
 * Error 1050 Errors in database
 * Error 1047 File was not loaded
 * Error 1046 Not found file
 * Error 1045 you what change logo for another user, it can do only admin
 * Error 1044 userid must be numeric
 * Error 1049 Problem with convert image: '.$e->getMessage());
 * Error 1048 File are not png-image

#Admin
Methods for admin only
## Settings

 returned all config. Passwords will be removed.


This function access only admin


URL: http://freehackquest.com/api/admin/settings.php

Input params

 * token - (guid) secret token

Errors
 * Error 1280 This method only for admin

#Events
Events/News from the system or by admin
## Calculate events after some id

 Method for calculate last events


This function access all


URL: http://freehackquest.com/api/events/count.php

Input params

 * type - (string) filter by type
 * id - (integer) after this id will be calculate count of events

Errors
 * Error 1227 Errors in database
 * Error 1226 id must be integer
 * Error 1225 Not found parameter "id"

## Delete event

 Method for remove event


This function access admin


URL: http://freehackquest.com/api/events/delete.php

Input params

 * token - (string) access token
 * id - (integer) id of event

Errors
 * Error 1006 Errors in database
 * Error 1005 incorrect id
 * Error 1004 not found parameter id
 * Error 1003 access denie. you must be admin.

## Get event

 Method for get event info


This function access all


URL: http://freehackquest.com/api/events/get.php

Input params

 * id - (integer) id of event

Errors
 * Error 1223 Errors in database
 * Error 1222 not found event with this id
 * Error 1221 incorrect id
 * Error 1220 not found parameter id

## Insert event

 Method for insert event


This function access admin


URL: http://freehackquest.com/api/events/insert.php

Input params

 * token - (string) token
 * type - (string) type of event
 * message - (string) message of event

Errors
 * Error 1230 access denie. you must be admin.
 * Error 1231 not found parameter type
 * Error 1232 not found parameter message
 * Error 1233 message must be informative! (more than 3 character)

## List of events

 Method returned list of last events


This function access authorized users


URL: http://freehackquest.com/api/events/list.php

Input params

 * token - (string) access token for user
 * type - (string) filter by type (or empty)
 * id - (integer) all events after 'id' (or -1 = last 50 records)

Errors
 * Error 1185 Errors in database
 * Error 1229 Errors in database
 * Error 1228 Id must be integer

## Update event

 Method for update event


This function access admin


URL: http://freehackquest.com/api/events/update.php

Input params

 * token - (string) access token for user
 * type - (string) type of event
 * id - (integer) identificztor of event
 * message - (string) message of event

Errors
 * Error 1256 not found parameter message
 * Error 1257 incorrect id
 * Error 1254 not found parameter id
 * Error 1255 not found parameter type
 * Error 1253 access denie. you must be admin.
 * Error 1258 Errors in database

#Games
Methods for work with games
## Choose Game

 select game and it will be write to user session.


This function access authorized users


URL: http://freehackquest.com/api/games/choose.php

Input params

 * token - (guid) secret token
 * id - (string) Identificator of the game

Errors
 * Error 1176 Error 705: incorrect id
 * Error 1175 $errmsg
 * Error 1180 not found parameter id
 * Error 1178 Game with id='.$game_id.' are not exists
 * Error 9999 test '.json_encode(APIHelpers::$FHQSESSION));
 * Error 1179 Errors in database

## Delete Game

 remove game from system (and all requaried records)


This function access admin only


URL: http://freehackquest.com/api/games/delete.php

Input params

 * gameid - (integer) Identificator of the game
 * token - (guid) token

Errors
 * Error 1154 Errors in database
 * Error 1149 access denie. you must be admin.
 * Error 1151 Errors in database
 * Error 1150 not found parameter "id"
 * Error 1153 incorrect id
 * Error 1200 Game #'.$gameid.' does not exists.

## Export Game Info with logo

 Method returned zip-archive


This function access admin


URL: http://freehackquest.com/api/games/export.php

Input params

 * gameid - (integer) Identificator of the game (defualt current id)
 * token - (guid) token

Errors
 * Error 1335 Could not create zip-file
 * Error 1334 Could not create zip-file (Please check access t folder files/dumps/)
 * Error 1336 Does not found game with this id
 * Error 1194 Denie access (only for admin)
 * Error 1333 "gameid" must be numeric
 * Error 1332 Errors in database

## Get Game Info

 Mthod returned information about game


This function access all


URL: http://freehackquest.com/api/games/get.php

Input params

 * gameid - (integer) Identificator of the game (defualt current id)
 * token - (guid) token

Errors
 * Error 1169 Errors in database
 * Error 1171 Does not found game with this id
 * Error 1170 "gameid" must be numeric

## Import game




This function access admin only


URL: http://freehackquest.com/api/games/import.php

Input params

 * files - (POST-FILES) files
 * token - (guid) token

Errors
 * Error 1348 Could not open zip-archive
 * Error 1345 This method only for admin
 * Error 1346 Not found files '.count($_FILES));
 * Error 1347 Error with files '.$_FILES[$filename]["error"]);

## Insert Game Info

 Method for insert game


This function access admin only


URL: http://freehackquest.com/api/games/insert.php

Input params

 * title - (string) name of the game
 * token - (guid) token
 * description - (string) some description of the game
 * uuid - (string) Global Identificator of the game
 * date_start - (datetime) when game will be started
 * form - (string) look types (online or offline)
 * date_stop - (datetime) when game will be stoped
 * type_game - (string) type of the game, currently only possible: jeopardy
 * logo - (string) link to the picture (will be depricated)
 * state - (string) look types (copy, unlicensed copy and etc.)
 * date_restart - (datetime) when game will be restarted
 * organizators - (string) who make this game

Errors
 * Error 1160 access denie. you must be admin.
 * Error 1161 not found parameter "'.$k.'"
 * Error 1162 incorrect owner
 * Error 1163 Errors in database

## List Of Games

 Method will be returned list of the games


This function access all


URL: http://freehackquest.com/api/games/list.php

Input params

 * token - (guid) token

Errors
 * Error 1193 Errors in database

## Scoreboard

 Method will be returned scoreboard for game


This function access all


URL: http://freehackquest.com/api/games/scoreboard.php

Input params

 * gameid - (string) Identificator of the game
 * token - (guid) token

Errors
 * Error 1331 Parameter "gameid" does not found
 * Error 1089 Errors in database
 * Error 1088 Parameter "gameid" must be numeric

## Update Game Info

 Method for update game info


This function access admin only


URL: http://freehackquest.com/api/games/update.php

Input params

 * title - (string) name of the game
 * token - (guid) token
 * description - (string) some description of the game
 * date_start - (datetime) when game will be started
 * form - (string) look types (online or offline)
 * date_stop - (datetime) when game will be stoped
 * type_game - (string) type of the game, currently only possible: jeopardy
 * state - (string) look types (copy, unlicensed copy and etc.)
 * date_restart - (datetime) when game will be restarted
 * organizators - (string) who make this game
 * id - (string) Identificator of the game

Errors
 * Error 1159 Error 756: access denie. you must be admin.
 * Error 1158 Errors in database
 * Error 1324 Game #'.$gameid.' does not exists.
 * Error 1325 Errors in database
 * Error 1155 not found parameter "id"
 * Error 1157 Does not found parameter "'.$k.'"
 * Error 1156 incorrect "id"

## Update Game Rules

 Method for update game rules


This function access admin only


URL: http://freehackquest.com/api/games/update_rules.php

Input params

 * rules - (string) some rules
 * id - (string) Identificator of the game

Errors
 * Error 1322 not found parameter "rules"
 * Error 1323 Errors in database
 * Error 1320 not found parameter "id"
 * Error 1321 "id" must be numeric
 * Error 1326 Game #'.$gameid.' does not exists.
 * Error 1327 Errors in database
 * Error 1319 access denie. you must be admin.

## Recalculate Score (helpers method)

 It's helpers method for update score for current user for selected game


This function access authorized users


URL: http://freehackquest.com/api/games/update_score.php

Input params

 * gameid - (Integer) Identificator of game
 * token - (guid) token

Errors
 * Error 1191 $errmsg
 * Error 1328 Not found parameter "gameid"
 * Error 1174 Errors in database
 * Error 1173 Game #'.$gameid.' does not exists
 * Error 1172 gameid must be numeric

## Upload logo

 


This function access admin only


URL: http://freehackquest.com/api/games/upload_logo.php

Input params

 * gameid - (string) Identificator of the game
 * files - (POST-FILES) files
 * token - (guid) token

Errors
 * Error 1051 Not found parameter gameid
 * Error 1052 gameid must be numeric
 * Error 1053 This method only for admin
 * Error 1054 Not found files '.count($_FILES));
 * Error 1055 File was not loaded
 * Error 1056 File are not png-image
 * Error 1057 Problem with convert image: '.$e->getMessage());
 * Error 1058 Errors in database
 * Error 1329 Error with files '.$_FILES[$filename]["error"]);

#Updates
Methods for update database
## Install Updates

 Method for install updates for database


This function access admin only


URL: http://freehackquest.com/api/updates/install_updates.php

Input params


Errors
 * Error 1007 This function allowed only for admin

#Quests
Methods for work with quests
## Delete Quest

 Method for delete quest


This function access admin only


URL: http://freehackquest.com/api/quests/delete.php

Input params

 * token - (string) token
 * questid - (string) Identificator of the quest

Errors
 * Error 1061 Access denied. You are not admin.
 * Error 1059 $message
 * Error 1063 Errors in database
 * Error 1062 parameter "questid" must be numeric
 * Error 1152 Errors in database
 * Error 1060 Not found parameter "questid"
 * Error 1190 Quest #'.$gameid.' does not exists.

## Export Quest Info With Files

 Method will be returned zip-archive 


This function access admin


URL: http://freehackquest.com/api/quests/export.php

Input params

 * token - (string) token
 * questid - (integer) Identificator of the quest (in future will be questid)

Errors
 * Error 1339 parameter "questid" must be numeric
 * Error 1338 Not found parameter "taskid"
 * Error 1340 Problem... may be incorrect game are selected?
 * Error 1341 Errors in database
 * Error 1342 Could not create zip-file (Please check access t folder files/dumps/)
 * Error 1343 Could not create zip-file
 * Error 1337 Denie access (only for admin)

## Delete File

 Method for delete file from the quest


This function access admin only


URL: http://freehackquest.com/api/quests/files_remove.php

Input params

 * token - (string) token
 * fileid - (string) Identificator of the file

Errors
 * Error 1304 File with id '.$fileid.' did not found.
 * Error 1305 Errors in database
 * Error 1300 it can do only admin
 * Error 1301 Parameter fileid did not found
 * Error 1302 Parameter fileid must be numeric
 * Error 1303 Errors in database

## Upload File

 Method for upload file to the quest


This function access admin only


URL: http://freehackquest.com/api/quests/files_upload.php

Input params

 * files - (POST-FILES) files
 * token - (string) token
 * questid - (string) Identificator of the quest

Errors
 * Error 1306 it can do only admin
 * Error 1307 Parameter questid did not found
 * Error 1313 Errors in database
 * Error 1312 Could not insert information about file
 * Error 1311 File was not loaded
 * Error 1310 "Error: " . $_FILES[$filename]["error"]
 * Error 1308 userid must be numeric
 * Error 1309 Not found files '.count($_FILES));

## Get Quest Info (users method)

 Method will be returned quest info 


This function access authorized users


URL: http://freehackquest.com/api/quests/get.php

Input params

 * token - (string) token
 * taskid - (integer) Identificator of the quest (in future will be questid)

Errors
 * Error 1148 Problem... may be incorrect game are selected?
 * Error 1065 Not found parameter "taskid"
 * Error 1064 $message
 * Error 1067 Errors in database
 * Error 1066 parameter "taskid" must be numeric

## Get Quest All Info (admin's method)

 Method will be returned all quest info.


This function access only admin


URL: http://freehackquest.com/api/quests/get_all.php

Input params

 * token - (string) token
 * questid - (integer) Identificator of the quest

Errors
 * Error 1314 Errors in database
 * Error 1083 Errors in database
 * Error 1082 parameter "questid" must be numeric
 * Error 1081 Not found parameter "questid"
 * Error 1080 Access denied

## Import Quest




This function access admin only


URL: http://freehackquest.com/api/quests/import.php

Input params

 * files - (POST-FILES) files
 * token - (guid) token

Errors
 * Error 1349 Not found files '.count($_FILES));
 * Error 1351 Could not open zip-archive
 * Error 1350 Error with files '.$_FILES[$filename]["error"]);
 * Error 1344 This method only for admin
 * Error 1352 Not found game

## Quest Insert

 Method will be add quest to the system


This function access admin only


URL: http://freehackquest.com/api/quests/insert.php

Input params

 * subject - (string) subject msut be one from types (look types)
 * text - (string) description of the quest
 * state - (enum) state of the quest, can be: open, broken, closed
 * score - (integer) how much +score for user after solve quest by user
 * name - (string) name of the quest
 * min_score - (integer) condition for opened quest for user
 * description_state - (string) you can add some descriptions for quest state
 * idauthor - (integer) will be depricated
 * token - (string) token
 * quest_uuid - (uuid) Global Identificator of the quest
 * author - (string) who make this quest
 * answer - (string) answer for this quest

Errors
 * Error 1164 $message
 * Error 1165 Access denied. You are not admin.
 * Error 1166 Not found parameter "'.$key.'"
 * Error 1167 e->getMessage()
 * Error 1168 Could not insert. PDO: '.$conn->errorInfo());

## Quest List

 Method will be returned quest list


This function access authorized users


URL: http://freehackquest.com/api/quests/list.php

Input params

 * filter_completed - (boolean) filter by completed quest (finished quests)
 * filter_current - (boolean) filter by in progress quests (taked)
 * filter_subjects - (string) filter by subjects quests (for example: "hashes,trivia" and etc. also look types)
 * token - (string) token
 * filter_open - (boolean) filter by open quests (it not taked)

Errors
 * Error 1094 $message
 * Error 1095 "Game was not selected."
 * Error 1096 Errors in database
 * Error 1097 Errors in database
 * Error 1099 Errors in database
 * Error 1100 Errors in database
 * Error 1101 Errors in database

## Try Pass Quest

 Method for check user answer for the quest


This function access authorized users


URL: http://freehackquest.com/api/quests/pass.php

Input params

 * token - (string) token
 * answer - (string) answer
 * questid - (integer) Identificator of the quest

Errors
 * Error 1212 Not found parameter "questid"
 * Error 1213 Not found parameter "answer"
 * Error 1211 $message
 * Error 1216 Answer incorrect. Levenshtein distance: '.$levenshtein);
 * Error 1217 Quest already passed
 * Error 1214 Parameter "answer" must be not empty
 * Error 1215 Parameter "questid" must be numeric
 * Error 1218 Not found quest
 * Error 1219 Errors in database
 * Error 1318 Your already try this answer. Levenshtein distance: '.$levenshtein);

## Quest Update

 Method will be update quest info


This function access admin only


URL: http://freehackquest.com/api/quests/update.php

Input params

 * subject - (string) subject msut be one from types (look types)
 * text - (string) description of the quest
 * state - (string) state of the quest, can be: open, broken, closed
 * score - (string) how much +score for user after solve quest by user
 * name - (string) name of the quest
 * questid - (integer) Identificator of the quest
 * min_score - (string) condition for opened quest for user
 * description_state - (string) you can add some descriptions for quest state
 * token - (string) token
 * idauthor - (integer) will be depricated
 * author - (string) who make this quest
 * answer - (string) answer for this quest

Errors
 * Error 1025 Not found parameter "questid"
 * Error 1024 Access denied. You are not admin.
 * Error 1027 Not found parameter "'.$key.'"
 * Error 1026 parameter "questid" must be numeric
 * Error 1023 $message
 * Error 1028 e->getMessage()

#Security
Methods for login, logout, registration and restore password.
## Login

 Method for login user in the system


This function access all


URL: http://freehackquest.com/api/security/login.php

Input params

 * password - (string) Password of a user
 * client - (string) Indentifier for frontend
 * email - (string) Identificator of the user

Errors
 * Error 1316 Parameter password was not found
 * Error 1002 email or/and password was not found in system 
 * Error 1001 Parameter email was not found

## Logout

 Methods for logout from system


This function access authorized users


URL: http://freehackquest.com/api/security/logout.php

Input params

 * token - (string) access token for user

Errors

## Registration

 Method for registration in the system.


This function access all


URL: http://freehackquest.com/api/security/registration.php

Input params

 * client - (string) indentifier of frontend
 * captcha - (string) here -> api/captcha.php
 * email - (string) user's email

Errors
 * Error 1043 Parameter captcha was not found
 * Error 1287 [Registration] Sorry registration is broken. Please send report to the admin about this.
 * Error 1192 [Registration] This e-mail was already registered.
 * Error 1011 [Registration] Invalid e-mail address.
 * Error 1012 [Registration] Captcha is not correct, please "Refresh captcha" and try again
 * Error 1013 Parameter email was not found

## Restore password

 Methods for restore user password.


This function access all


URL: http://freehackquest.com/api/security/restore.php

Input params

 * client - (string) indentifier of frontend
 * captcha - (string) here -> api/captcha.php
 * email - (string) User's email

Errors
 * Error 1042 [Restore] This e-mail was not registered.
 * Error 1315 [Restore] Sorry restore is broken. Please send report to the admin about this.
 * Error 1040 [Restore] Captcha is not correct, please "Refresh captcha" and try again
 * Error 1041 [Restore] Invalid e-mail address. 
 * Error 1038 Parameter email was not found
 * Error 1039 Parameter captcha was not found

#Public
Methods for get public info
## Public info

 this is method send public information, for example:
 cities, quests, winners


This function access all


URL: http://freehackquest.com/api/public/info.php

Input params


Errors
 * Error 1283 Errors in database
 * Error 1282 Errors in database
 * Error 1289 Errors in database
 * Error 1288 Errors in database
 * Error 1290 Errors in database
 * Error 1291 Errors in database

## Enums

 list of some types, for example:
 questTypes, questStates, userStatuses and etc.


This function access all


URL: http://freehackquest.com/api/public/types.php

Input params


Errors

#Feedback
Methods for work with feedback
## Delete Feedback

 remove feedback and all submessages for it


This function access admin only


URL: http://freehackquest.com/api/feedback/delete.php

Input params

 * token - (string) token
 * id - (string) Identificator of the feedback

Errors
 * Error 1243 access denie. you must be admin.
 * Error 1245 incorrect id
 * Error 1244 not found parameter id
 * Error 1246 Errors in database

## Delete Feedback Submessage

 delete submesage for feedback 


This function access admin only


URL: http://freehackquest.com/api/feedback/deletemessage.php

Input params

 * token - (string) token
 * id - (string) Identificator of the feedback message

Errors
 * Error 1270 incorrect id
 * Error 1271 Errors in database
 * Error 1269 not found parameter id
 * Error 1264 access denie. you must be admin.

## Get Feedback Info

 Method will be returned id, type and text - need for editing


This function access admin only


URL: http://freehackquest.com/api/feedback/get.php

Input params

 * token - (string) token
 * id - (string) Identificator of the feedback

Errors
 * Error 1267 Errors in database
 * Error 1281 Parameter id must be numeric
 * Error 1266 not found parameter id
 * Error 1265 access denie. you must be admin.

## Get Feedback Message Info

 Method will be returned id, text for feedback message - need for editing


This function access admin only


URL: http://freehackquest.com/api/feedback/getmessage.php

Input params

 * token - (string) token
 * id - (string) Identificator of the feedback message

Errors
 * Error 1272 access denie. you must be admin.
 * Error 1273 not found parameter id
 * Error 1274 Errors in database

## Feedback Insert

 Method will be add feedback


This function access authorized users


URL: http://freehackquest.com/api/feedback/insert.php

Input params

 * text - (string) text message
 * token - (string) token
 * type - (string) type of feedback - look in types

Errors
 * Error 1241 e->getMessage()
 * Error 1240 Could not insert. PDO: '.$conn->errorInfo());
 * Error 1237 not found parameter type
 * Error 1239 text must be informative! (more than 3 character)
 * Error 1242 not found parameter text

## Feedback Message Insert

 Method will be add feedback message to feedback


This function access authorized users


URL: http://freehackquest.com/api/feedback/insertmessage.php

Input params

 * feedbackid - (integer) type of feedback id
 * text - (string) text message
 * token - (string) token

Errors
 * Error 1250 not found parameter text
 * Error 1252 Errors in database
 * Error 1247 " added message can only admin and author of topic."
 * Error 1251 incorrect feedbackid
 * Error 1249 Errors in database
 * Error 1248 not found parameter feedbackid

## Feedback List

 Method will be list feedbacks and feedback messages to them.
 For admin: will be returned all feedbacks for user only user's feedback


This function access authorized users


URL: http://freehackquest.com/api/feedback/list.php

Input params

 * feedbackid - (integer) type of feedback id
 * text - (string) text message
 * token - (string) token

Errors
 * Error 1234 parameter "page" must be numeric
 * Error 1235 parameter "onpage" must be numeric
 * Error 1236 Errors in database
 * Error 1238 Errors in database

## Feedback Update

 Method for change feedback text


This function access admin only


URL: http://freehackquest.com/api/feedback/update.php

Input params

 * text - (string) text message
 * token - (string) token
 * type - (string) tyep of feedback
 * id - (integer) feedback id

Errors
 * Error 1268 access denie. you must be admin.
 * Error 1263 Errors in database
 * Error 1262 not found parameter text
 * Error 1261 Parameter id must be integer
 * Error 1260 not found parameter type
 * Error 1259 not found parameter id

## Feedback Message Update

 Method for change feedback text


This function access admin only


URL: http://freehackquest.com/api/feedback/updatemessage.php

Input params

 * text - (string) text message
 * token - (string) token
 * id - (integer) feedback message id

Errors
 * Error 1278 not found parameter text
 * Error 1279 Parameter id must be integer
 * Error 1275 access denie. you must be admin.
 * Error 1276 not found parameter id
 * Error 1277 Errors in database

