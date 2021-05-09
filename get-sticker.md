* route stickers/category
**method : GET**

**Respone**

```json
{
    "status": 200,
    "data": [
        {
            "name": "IMG_6802.PNG",
            "link_original": "http://beta.ads.api.techres.vn:3002/public/stickers/customers/01/IMG_6802.PNG",
            "id_category": 1
        },
        {
            "name": "1.gif",
            "link_original": "http://beta.ads.api.techres.vn:3002/public/stickers/customers/08_Heo_Cute/1.gif",
            "id_category": 15
        },
        {
            "name": "1.gif",
            "link_original": "http://beta.ads.api.techres.vn:3002/public/stickers/customers/17_Minions/1.gif",
            "id_category": 18
        }
    ],
    "message": "success"
}



* route stickers/:id
**method : GET**

**Respone**

```json
{
    "status": 200,
    "data": [
        {
            "_id": "5f915dbdada5ade1de609240",
            "name": "IMG_6799.PNG",
            "link_original": "http://beta.ads.api.techres.vn:3002/public/stickers/customers/01/IMG_6799.PNG",
            "id_category": "1"
        },
        {
            "_id": "5f915dfaada5ade1de609241",
            "name": "IMG_6801.PNG",
            "link_original": "http://beta.ads.api.techres.vn:3002/public/stickers/customers/01/IMG_6801.PNG",
            "id_category": "1"
        },
        {
            "_id": "5f915e06ada5ade1de609242",
            "name": "IMG_6802.PNG",
            "link_original": "http://beta.ads.api.techres.vn:3002/public/stickers/customers/01/IMG_6802.PNG",
            "id_category": "1"
        }
  ]
}