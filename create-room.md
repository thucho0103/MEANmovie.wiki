## Authorization : Bearer + token
* route user/create-room
**method : POST**

*body*

```json 
{
    "user_first_id":"6090e083e685b63a779a0834",
    "user_second_id":"6090c717ace0a019747eed9f"
}
**Respone**
```json
 {
    "status": 200,
    "data": {
        "_id": "6092cbe1e569593354508083",
        "userFirstId": "6090e083e685b63a779a0834",
        "userSecondId": "6090c717ace0a019747eed9f"
    },
    "message": "success"
}