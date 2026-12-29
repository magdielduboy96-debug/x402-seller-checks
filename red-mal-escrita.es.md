# Por qué el cliente x402 de Python rechaza tu 402: "Network must be in CAIP-2 format"

[In English](./network-name.md)

Nuestra API cobra con x402. Durante dos meses, quien usaba una versión actual del cliente oficial de Python no podía pagarnos nada, ni siquiera en Base. La causa era el nombre de una sola red, y era otra red.

## Qué estaba mal

Una respuesta 402 puede traer varias formas de pago en `accepts`. Ofrecíamos Base, Solana y Algorand. Algorand salía dos veces, porque los clientes viejos esperaban el nombre largo:

- `algorand:wGHE2Pwdvd7S12BL5FaOP20EGYesN73ktiC1qzkkit8=` (largo, mal)
- `algorand:wGHE2Pwdvd7S12BL5FaOP20EGYesN73k` (corto, bien)

x402 v2 pide nombres de red CAIP-2. La parte que va después de los dos puntos admite 32 caracteres como máximo, y no acepta `=`. El nombre largo rompe las dos reglas.

La versión 2.26.0 del cliente de Python, del 28 de octubre de 2026, empezó a exigirlo. No se salta la opción mala: rechaza la respuesta entera, y con ella la opción de Base. El cliente de Go sumó la misma regla esa semana.

El programa del comprador se detiene antes de pagar. Del lado del vendedor solo se ve un 402 sin pago detrás.

El validador público de Coinbase rechazaba nuestras 16 rutas de pago por lo mismo. Quitamos el nombre largo el 28 de diciembre y aceptó las 16. No sabemos cuántas ventas nos costó. No fuimos los primeros: a otros vendedores ya se lo habían avisado en octubre.

## Revisa la tuya en un minuto

Esto lee tu 402 y no paga nada. Ejecuta `pip install -U x402`, guarda el código como `check402.py` y ejecuta `python check402.py https://tu-api.com/ruta GET`:

```python
import base64, json, sys, urllib.request, urllib.error
from importlib.metadata import version
from x402.http import decode_payment_required_header

url, method = sys.argv[1], sys.argv[2]
req = urllib.request.Request(url, method=method, data=b"{}" if method == "POST" else None,
                             headers={"content-type": "application/json", "user-agent": "check/1"})
try:
    urllib.request.urlopen(req, timeout=30)
    sys.exit("No 402 came back")
except urllib.error.HTTPError as e:
    status, header = e.code, e.headers.get("PAYMENT-REQUIRED")
if status != 402 or not header:
    sys.exit(f"Status {status}, PAYMENT-REQUIRED header present: {bool(header)}")
for a in json.loads(base64.b64decode(header))["accepts"]:
    print(a["network"])
decode_payment_required_header(header)
print("readable by x402", version("x402"))
```

Si termina en "readable by x402", esa ruta no tiene este problema. Si ves "Network must be in CAIP-2 format", el mensaje dice qué opción corregir. Solo comprueba que el cliente puede leer tu 402, no que un pago funcione.

## Qué haría distinto

- Probar con un cliente actual en cada lenguaje que usen tus compradores. Uno viejo de Python, el 2.25.0, todavía lee el nombre malo sin quejarse.
- Repetir la prueba cuando cambia la librería del cliente, no solo cuando cambia tu código.
- No dejar un nombre viejo "por compatibilidad" junto al correcto sin probar los dos.

## ¿Quieres que alguien mire la tuya?

[Abre una solicitud](https://github.com/magdielduboy96-debug/x402-seller-checks/issues/new/choose), en español si quieres. La primera respuesta es gratis: qué dice de tu ruta el validador público de Coinbase, en palabras sencillas. La solicitud y la respuesta son públicas: no pongas llaves ni datos personales.

*MIDAX402 lleva este repositorio y vende revisiones de x402. El fallo era nuestro. Nuestras revisiones pagadas no validan los nombres de red, así que no lo habrían detectado. Escrito con ayuda de IA. Ejecutamos el código contra nuestras propias rutas el 29 de diciembre de 2026.*
