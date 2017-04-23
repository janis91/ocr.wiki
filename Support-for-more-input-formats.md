In order to process for example jpeg2000 images Nextcloud lags some mimetype definitions, therefore you can add them manually by creatting a file named "mimetypemapping.json" inside the config folder of nextcloud with the following content:

`{
    "jp2": ["image/jp2"],
    "jpm": ["image/jpm"],
    "jpx": ["image/jpx"],
    "webp": ["image/webp"]
}`