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
**POST** form-data multipart
```json
 body :
 {
   "image" : "url"
 }
 {
    "status": 200,
    "data": "", \\link ảnh
    "message": "success"
}
```
## tìm ảnh theo tên
* route /post/get-image  method : 
**GET** param file_name
```json
{
    "status": 200,
    "data": "", "link ảnh"
    "message": "success"
}
```
## up bài
* route /post/create  method : 
**POST**
```json
 body :
{
    "title": "Honda Vario 125 t10 2020 chạy 800km chính chủ bstp",
    "type" : "1"
    "images": [
        "https://cdn.chotot.com/Zo4M6spUf5K0JT0u4sh_pjQIxebt46odJEnt7XAKQu0/preset:view/plain/3db13294900829e26648c383a8c31e03-2716897610569815061.jpg",
        "https://cdn.chotot.com/HeYFzJOxBFku3iiWGG-n54eBiMd2G29ZWLkPHdzl3sY/preset:view/plain/962f4d886d23e043352761ac1dfb1302-2716897608937815364.jpg",
        "https://cdn.chotot.com/IrTynbr4gg3x3qAd5xyirhFlMmsFHosR6FeC1N4jUE0/preset:view/plain/6eb85b23d87801a17604cf8ce32ed7e7-2716897608553990061.jpg",
        "https://cdn.chotot.com/HeYFzJOxBFku3iiWGG-n54eBiMd2G29ZWLkPHdzl3sY/preset:view/plain/962f4d886d23e043352761ac1dfb1302-2716897608937815364.jpg"
    ],
    "price": "39.700.000",
    "content": "vario tháng 10 2020 xe chạy được 800km xe như mới ko trầy chính chủ xem xe tại nhà a c e nào mua được công chứng liền",
    "details": {
        "brand": "Honda",
        "model": "Vario",
        "production_location": "Nhập khẩu",
        "km_used": "800",
        "status": "Đã sử dụng",
        "fuel": "Xăng",
        "capacity": "",
        "color": ""
    },
    "phone_number":"0702588767",
    "address": "470/17 Tô Ký, Quận 12, TP HCM"
}
```
Respone:
```json
{
    "status": 200,
    "data": {
        "images": [
            "https://cdn.chotot.com/Zo4M6spUf5K0JT0u4sh_pjQIxebt46odJEnt7XAKQu0/preset:view/plain/3db13294900829e26648c383a8c31e03-2716897610569815061.jpg",
            "https://cdn.chotot.com/HeYFzJOxBFku3iiWGG-n54eBiMd2G29ZWLkPHdzl3sY/preset:view/plain/962f4d886d23e043352761ac1dfb1302-2716897608937815364.jpg",
            "https://cdn.chotot.com/IrTynbr4gg3x3qAd5xyirhFlMmsFHosR6FeC1N4jUE0/preset:view/plain/6eb85b23d87801a17604cf8ce32ed7e7-2716897608553990061.jpg",
            "https://cdn.chotot.com/HeYFzJOxBFku3iiWGG-n54eBiMd2G29ZWLkPHdzl3sY/preset:view/plain/962f4d886d23e043352761ac1dfb1302-2716897608937815364.jpg"
        ],
        "_id": "6086bdf54117ab31d81b65ef",
        "title": "Honda Vario 125 t10 2020 chạy 800km chính chủ bstp",
        "type" : "1"
        "price": "39700000",
        "content": "vario tháng 10 2020 xe chạy được 800km xe như mới ko trầy chính chủ xem xe tại nhà a c e nào mua được công chứng liền",
        "details": {
            "brand": "Honda",
            "model": "Vario",
            "production_location": "Nhập khẩu",
            "km_used": 800,
            "status": "Đã sử dụng",
            "fuel": "Xăng",
            "capacity": "",
            "color": ""
        },
        "phone_number": "0702588767",
        "address": "470/17 Tô Ký, Quận 12, TP HCM",
        "user_id": "608689a0364a390015116ea2",
"first_name": "name",
"last_name": "last_name",
        "date_upload": "2021-04-26T13:19:49.549Z"
    },
    "message": "success"
}
```