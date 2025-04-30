# Basic Usage

## Creating Simple QR Codes

### Text QR Code
```python
from qrcodex import QRCodeX

qr = QRCodeX()
qr.add_data("Hello, World!")
qr.generate("output.png")
```

### URL QR Code
```python
qr = QRCodeX()
qr.add_data("https://example.com")
qr.generate("url.png")
```
