## Authorization : Bearer + token
## lấy danh sách bài viết 
* route /post/get-all  method : 
**GET**
```json
 {
    "status": 200,   "data": [
        {
            "list_pictures": [
                "https://res.cloudinary.com/teadragon/image/upload/v1615949422/kx3xx6wdqwgnwwjdb2gk.jpg",
                "https://res.cloudinary.com/teadragon/image/upload/v1615949422/kx3xx6wdqwgnwwjdb2gk.jpg",
                "https://res.cloudinary.com/teadragon/image/upload/v1615949422/kx3xx6wdqwgnwwjdb2gk.jpg"
            ],
            "_id": "60516fe2589581064066f0e1",
            "userId": "60507e43b3429f49f4764224",
            "content": "bai post dau tien",
            "description": "mo ta bai post",
            "dateUpload": "2021-03-17T02:56:34.776Z",
            "__v": 0
        }
    ],
    "message": "success"
}
```
## up ảnh lấy link trả về 
* route /post/upload-image  method : 
**POST**
```json
 body :
 {
   "img" : "url"
 }
 {
    "status": 200,
    "data": null,
    "message": "success"
}
```
## up bài
* route /post/create  method : 
**POST**
```json
 body :
 {
    "content": "bai post dau tien",
    "description": "mo ta bai post",
    "content": "content bai post",
     "phone_number" : "0905123456",
    "list_pictures": [
        "https://res.cloudinary.com/teadragon/image/upload/v1615949422/kx3xx6wdqwgnwwjdb2gk.jpg",
        "https://res.cloudinary.com/teadragon/image/upload/v1615949422/kx3xx6wdqwgnwwjdb2gk.jpg",
        "https://res.cloudinary.com/teadragon/image/upload/v1615949422/kx3xx6wdqwgnwwjdb2gk.jpg"
    ],
    "company_name" : "ten cong ty",
    "device_name" : "ten cua may",
    "status" : "trang thai",
    "capacity" : "dung luong",
    "address" : "dia chi",
 }
 {
    "status": 200,
    "data": null,
    "message": "success"
}
```