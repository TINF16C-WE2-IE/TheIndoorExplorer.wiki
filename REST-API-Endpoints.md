## ?maplist
Returns all maps that the user has access to (public/private).

#### Request Params
none

#### Example Result
```
[
{"id":1,"name":"Map1","visibility":0,"permission":0,"favorite":false},
{"id":2,"name":"Map2","visibility":0,"permission":0,"favorite":false}
]
```

## ?jsonmap
Returns map data of a specific map if the user has access.

#### Request Params
* GET mapid: number

#### Example Result
```
{"id":1,"name":"Map1","floors":[{"walls":[],"portals":[]}],"visibility":0,"permission":0,"favorite":false}
```
## ?insertupdatemap
Save edited map.

#### Request Params
* POST BODY:
```
{"id":1,"name":"Map1","floors":[{"walls":[],"portals":[]}],"visibility":0,"permission":0,"favorite":false}
```

## ?userinfo
Return info about logged in user.

#### Request Params
none

#### Example Results
```
{"info":"Info: No user logged in"}
```
```
{"id":12,"username":"test@nubenum.de"}
```

## ?logout
Log out user.

#### Request Params
none
