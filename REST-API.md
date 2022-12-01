# Nexpo

## Overview

## Paths

## GET /api/awss3/{documentName}

_Parameters_

```
Type Name Description Schema
path documentNa
me
required
```
```
string
```
_Responses_

```
Code Description Links
200 Success No Links
```
## DELETE /api/awss3/{documentName}

_Parameters_

```
Type Name Description Schema
path documentNa
me
required
```
```
string
```
_Responses_

```
Code Description Links
200 Success No Links
```
## POST /api/awss3/{name}

_Parameters_

```
Type Name Description Schema
path name
required
```
```
string
```
_Responses_


```
Code Description Links
200 Success No Links
```
### GET /api/companies

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### POST /api/companies

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/companies/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```

### PUT /api/companies/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/companies/me

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### PUT /api/companies/me

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```

### DELETE /api/companies/{name}

_Parameters_

```
Type Name Description Schema
path name
required
```
```
string
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/events

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### POST /api/events

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/events/{id}

_Parameters_


```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### PUT /api/events/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/events/{id}/tickets

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_


```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### POST /api/session/signin

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### POST /api/session/forgot_password

_Responses_

```
Code Description Links
204 Success No Links
```
### POST /api/session/reset_password

_Responses_

```
Code Description Links
204 Success No Links
```
### POST /api/signup/initial

_Responses_

```
Code Description Links
204 Success No Links
```
### POST /api/signup/finalize

_Responses_


```
Code Description Links
204 Success No Links
```
### POST /api/signup/representative

_Responses_

```
Code Description Links
204 Success No Links
```
### GET /api/students/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### PUT /api/students/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```

### GET /api/students/me

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### PUT /api/students/me

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/applications/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### PUT /api/applications/{id}

_Parameters_


```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### DELETE /api/applications/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
204 Success No Links
```
### POST /api/applications/company/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
201 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```

### GET /api/applications/my/company

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/applications/my/student

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/applications/accepted/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```

### GET /api/timeslots/company/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/timeslots/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### PUT /api/timeslots/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_


```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### DELETE /api/timeslots/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
204 Success No Links
```
### GET /api/timeslots/companies

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### PUT /api/timeslots/book/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_


```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### PUT /api/timeslots/unbook/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### POST /api/timeslots/add

_Responses_

```
Code Description Links
201 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/tickets

_Responses_


```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### POST /api/tickets

_Responses_

```
Code Description Links
201 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### POST /api/tickets/add

_Responses_

```
Code Description Links
201 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/tickets/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
string (uuid)
```
_Responses_


```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### PUT /api/tickets/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### DELETE /api/tickets/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
204 Success No Links
```
### GET /api/tickets/id/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/users

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### GET /api/users/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### PUT /api/users/{id}

_Parameters_


```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### DELETE /api/users/{id}

_Parameters_

```
Type Name Description Schema
path id
required
```
```
integer (int32)
```
_Responses_

```
Code Description Links
204 Success No Links
```
### GET /api/users/me

_Responses_

```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### PUT /api/users/me

_Responses_


```
Code Description Links
200 Success
```
```
Content
text/plain
application/json
text/json
```
```
No Links
```
### DELETE /api/users/me

_Responses_

```
Code Description Links
200 Success No Links
```