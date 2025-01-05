les images doivent être 1000x1500 pixels 300 dpi. Pour les ajouter les drag dans la liste de project. dans le terminal inscire 

- Pour initializer un nouveau repo (faire une fois sur un nouveau ordi) `pip install -r image_processing/requirements.txt `
- `python image_processing/compress.py`

pour chaque image:
```json
    {
       *  "id": "LB00183",

       *  "src": "LB00183.jpg",

       *  "additional-images": [
            {
                "src": "LB00184.jpg",
                "photo-credit": "photo-credit-0"      (0:laurence, 1:champagne, 2:débora)
            },
            {
                "src": "LB00185.jpg",
                "photo-credit": "photo-credit-0"
            }
        ],

       *  "available": true,

        * "title": "@@untitled",      (ou sinon le titre de l'oeuvre)

        * "dimension": "24\" x 36\"",

        * "technique": [
            "acrylic",
            "on-canvas"
        ],

        * "year": 2023,

        * "price": 1166,

        * "buy-ref": "mailto:laurence.belzile.arts@gmail.com",     (ou l'adresse de champagne et paradis)

        * "expo-only": false,

        * "expo": null,

        * "photo-credit": "photo-credit-0",

        * "width": "60%"       (voir le wiki)
    }, 
```