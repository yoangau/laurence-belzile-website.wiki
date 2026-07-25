les images doivent être 1000x1500 pixels 300 dpi. Pour les ajouter les drag dans la liste de project. dans le terminal inscire 

- Pour initializer un nouveau repo (faire une fois sur un nouveau ordi):
```sh
python3 -m venv venv
source venv/bin/activate
# Verify the command line starts with `(venv)`
pip3 install -r image_processing/requirements.txt
```

```sh
python3 image_processing/compress.py
```

pour chaque image:
 ```json
 {
    "id": "LB00183",
    "src": "LB00183.jpg",
    "additional-images": [
        {
            "src": "LB00184.jpg",
            "photo-credit": "photo-credit-0"
        },
        {
            "src": "LB00185.jpg",
            "photo-credit": "photo-credit-0"
        }
    ],
    "available": true,
    "title": "@@untitled",
    "dimension": "24\" x 36\"",
    "technique": [
        "acrylic",
        "on-canvas"
    ],
    "year": 2023,
    "price": 1166,
    "buy-ref": "mailto:laurence.belzile.arts@gmail.com",
    "expo-only": false,
    "expo": null,
    "photo-credit": "photo-credit-0",
    "width": "60%"
}
```

Reference internes:
- `additional-images.photo-credits` 
    0. laurence
    1. champagne
    2. débora
- `title`, utiliser `"@@untitled` ou le titre de l'oeuvre
- `width`, voir le wiki
- `buy-ref` doit être `mailto:laurence.belzile.arts@gmail.com` ou l'adresse de champagne et paradis