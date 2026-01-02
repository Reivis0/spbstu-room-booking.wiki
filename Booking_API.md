# 1. login

POST http://localhost:8081/api/v1/auth/login

Headers:

Content-Type: application/json

Request:
```
{
    "email": "student@arch.local",
    "password": "password"
}
```

Response:
```
{
    "profile": {
        "id": "1d29c6cf-5934-4685-92a4-8ed89db86711",
        "email": "student@arch.local",
        "role": "student"
    },
    "refresh_token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxZDI5YzZjZi01OTM0LTQ2ODUtOTJhNC04ZWQ4OWRiODY3MTEiLCJpc3MiOiJhcmNoaXRlY2h0LWJvb2tpbmctYXBpIiwiaWF0IjoxNzY2OTMxMjA5LCJleHAiOjE3NjY5MzQ4MDksImVtYWlsIjoic3R1ZGVudEBhcmNoLmxvY2FsIiwicm9sZSI6InN0dWRlbnQifQ.uEulRQR1hf6jSH_0AsX15wmfi-UZiBiMlkmy_w7rhVg",
    "access_token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxZDI5YzZjZi01OTM0LTQ2ODUtOTJhNC04ZWQ4OWRiODY3MTEiLCJpc3MiOiJhcmNoaXRlY2h0LWJvb2tpbmctYXBpIiwiaWF0IjoxNzY2OTMxMjA5LCJleHAiOjE3NjY5MzQ4MDksImVtYWlsIjoic3R1ZGVudEBhcmNoLmxvY2FsIiwicm9sZSI6InN0dWRlbnQifQ.uEulRQR1hf6jSH_0AsX15wmfi-UZiBiMlkmy_w7rhVg"
}
```

# 2. get rooms

GET http://localhost:8081/api/v1/rooms

Headers:

Authorization: Bearer <access_token>

Response:

```
[
    {
        "id": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
        "buildingId": "11111111-1111-1111-1111-111111111111",
        "name": "Аудитория 101",
        "code": "101",
        "capacity": 30,
        "features": "{\"projector\": true, \"whiteboard\": true}"
    },
    {
        "id": "bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb",
        "buildingId": "22222222-2222-2222-2222-222222222222",
        "name": "Аудитория 201",
        "code": "201",
        "capacity": 40,
        "features": "{\"projector\": true, \"whiteboard\": false}"
    }
]
```

# 3. get room by id

GET http://localhost:8081/api/v1/rooms/"id"

Headers:

Authorization: Bearer <access_token>

Response:

```
{
    "id": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
    "buildingId": "11111111-1111-1111-1111-111111111111",
    "name": "Аудитория 101",
    "code": "101",
    "capacity": 30,
    "features": "{\"projector\": true, \"whiteboard\": true}"
}
```

# 4. create booking

POST http://localhost:8081/api/v1/bookings

Headers:

Content-Type: application/json

Authorization: Bearer <access_token>

Request:

```
{
    "roomId": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
    "startsAt": "2026-12-10T10:00:00+03:00",
    "endsAt": "2026-12-10T11:00:00+03:00"
}
```

Response:

```
{
    "id": "ac7aa41e-d176-4dbe-aa5d-a63ada9ade79",
    "userId": "1d29c6cf-5934-4685-92a4-8ed89db86711",
    "roomId": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
    "startsAt": "2026-12-10T07:00:00Z",
    "endsAt": "2026-12-10T08:00:00Z",
    "status": "pending",
    "createdAt": "2025-12-28T17:19:58.42194488+03:00",
    "updatedAt": "2025-12-28T17:19:58.421963764+03:00"
}
```

# 5. get my bookings

GET http://localhost:8081/api/v1/bookings/my

Headers:

Authorization: Bearer <access_token>

Response:

```
[
    {
        "id": "8865e8d1-f7b1-42ce-81ae-57ac19378087",
        "userId": "1d29c6cf-5934-4685-92a4-8ed89db86711",
        "roomId": "bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb",
        "startsAt": "2025-11-26T07:00:00Z",
        "endsAt": "2025-11-26T08:00:00Z",
        "status": "pending",
        "createdAt": "2025-12-02T08:12:08.684566Z",
        "updatedAt": "2025-12-02T08:12:08.684566Z"
    },
    {
        "id": "1b4e3dc8-a6dc-4b03-a776-d5b908ba0530",
        "userId": "1d29c6cf-5934-4685-92a4-8ed89db86711",
        "roomId": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
        "startsAt": "2026-12-25T07:00:00Z",
        "endsAt": "2026-12-25T08:00:00Z",
        "status": "pending",
        "createdAt": "2025-12-02T09:12:06.642629Z",
        "updatedAt": "2025-12-02T09:12:06.642629Z"
    },
    {
        "id": "42237c4f-0b46-4666-bdb2-69115cf1bcdc",
        "userId": "1d29c6cf-5934-4685-92a4-8ed89db86711",
        "roomId": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
        "startsAt": "2026-12-24T07:00:00Z",
        "endsAt": "2026-12-24T08:00:00Z",
        "status": "pending",
        "createdAt": "2025-12-02T10:27:12.023034Z",
        "updatedAt": "2025-12-02T10:27:12.023034Z"
    }
]
```

# 6. get booking by id

GET http://localhost:8081/api/v1/bookings/"id"

Headers:

Authorization: Bearer <access_token>

Response:

```
{
    "id": "8865e8d1-f7b1-42ce-81ae-57ac19378087",
    "userId": "1d29c6cf-5934-4685-92a4-8ed89db86711",
    "roomId": "bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb",
    "startsAt": "2025-11-26T07:00:00Z",
    "endsAt": "2025-11-26T08:00:00Z",
    "status": "pending",
    "createdAt": "2025-12-02T08:12:08.684566Z",
    "updatedAt": "2025-12-02T08:12:08.684566Z"
}
```

# 7. delete booking by id

DELETE http://localhost:8081/api/v1/bookings/"id"

Headers:

Authorization: Bearer <access_token>

Response:

204 No Content

# 8. update booking by id

PUT http://localhost:8081/api/v1/bookings/"id"

Headers:

Content-Type: application/json

Authorization: Bearer <access_token>

Request:

```
{
    "roomId": "bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb",
    "startsAt": "2025-11-26T10:00:00+03:00",
    "endsAt": "2025-11-26T11:00:00+03:00"
}
```

Response:

```
{
    "id": "ac7aa41e-d176-4dbe-aa5d-a63ada9ade79",
    "userId": "1d29c6cf-5934-4685-92a4-8ed89db86711",
    "roomId": "bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb",
    "startsAt": "2025-11-11T07:00:00Z",
    "endsAt": "2025-11-11T08:00:00Z",
    "status": "pending",
    "createdAt": "2025-12-28T14:19:58.438952Z",
    "updatedAt": "2025-12-28T17:27:23.975402847+03:00"
}
```

# 9. refresh token

POST http://localhost:8081/api/v1/auth/refresh

Headers:

Content-Type: application/json

Request:
```
{
    "refresh_token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJmNjIzNmY4MC00NTFhLTRjMjgtYTI3Zi01ZjQwNmVmMmU2ODkiLCJpc3MiOiJhcmNoaXRlY2h0LWJvb2tpbmctYXBpIiwiaWF0IjoxNzY0MDgzNjMzLCJleHAiOjE3NjQwODcyMzMsInJvbGUiOiJhZG1pbiIsImVtYWlsIjoiYWRtaW5AYXJjaC5sb2NhbCJ9.xg5Du7zQSJnSioHC7MBVQp93yyYeBcgSfnrDNRun9XE"
}
```

Response:

```
{
    "access_token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxZDI5YzZjZi01OTM0LTQ2ODUtOTJhNC04ZWQ4OWRiODY3MTEiLCJpc3MiOiJhcmNoaXRlY2h0LWJvb2tpbmctYXBpIiwiaWF0IjoxNzY2OTMyMTI3LCJleHAiOjE3NjY5MzU3MjcsImVtYWlsIjoic3R1ZGVudEBhcmNoLmxvY2FsIiwicm9sZSI6InN0dWRlbnQifQ.uoU0GUX-f_GhPEPVZ1fPygBj6KwVsyC__XJoor8M1s4"
}
```

# 10. get my profile

GET http://localhost:8081/api/v1/auth/profile

Headers:

Authorization: Bearer <access_token>

Response:

```
{
    "email": "s***@arch.local",
    "firstname": "Student",
    "lastname": "One",
    "id": "1d29c6cf-5934-4685-92a4-8ed89db86711",
    "role": "student"
}
```

# 11. get buildings

GET http://localhost:8081/api/v1/buildings

Headers:

Authorization: Bearer <access_token>

Response:

```
[
    {
        "id": "11111111-1111-1111-1111-111111111111",
        "code": "B1",
        "name": "Главный корпус",
        "address": "ул. Пушкина, 1"
    },
    {
        "id": "22222222-2222-2222-2222-222222222222",
        "code": "B2",
        "name": "Физический корпус",
        "address": "ул. Лермонтова, 2"
    }
]
```

