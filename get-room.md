## Authorization : Bearer + token
* route user/create-room
**method : POST**

*body*

```json 
{
    "user_first_id":"60918ae827f8d643ed2c36f5",
    "user_first_name":"abcd",
    "user_second_id":"6090e083e685b63a779a0834",
    "user_second_name":"mmm"
}
**Respone**
```json
{
    "status": 200,
    "data": {
        "_id": "609753191db0ce1b24ae6fdc",
        "user_first_id": "60918ae827f8d643ed2c36f5",
        "user_second_id": "6090e083e685b63a779a0834",
        "room_check": "60918ae827f8d643ed2c36f56090e083e685b63a779a0834",
        "room_name": "abcd+mmm"
    },
    "message": "success"
}