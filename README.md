# Minifig Market

Tienda de minifiguras en Streamlit con MongoDB, hecha a partir de Baku-Market.

- Tienda: el link de Streamlit.
- Panel: el mismo link con `?jefe=1` al final, y tu `ADMIN_PASS`.
- La base de datos se llama `minifig_market` y vive en el mismo cluster que Baku-Market, sin mezclarse.

## Secrets (en Streamlit Cloud: Settings > Secrets)

```
MONGO_URI = "tu cadena de conexión de MongoDB"
ADMIN_PASS = "tu contraseña del panel"
TELEGRAM_TOKEN = "opcional"
TELEGRAM_CHAT_ID = "opcional"
```

Nunca subas tus secrets a GitHub.

## Bolsa de precios

En el panel, **📈 Bolsa**: anota el promedio vendido de BrickLink de cada figura y te salen tres precios (rápido, justo y alto). Ves cuáles suben y cuáles bajan. Nada cambia en la tienda hasta que tú aceptas.

El logo y el fondo están en `imagenes/`. Súbelos en **🎨 Personalizar Página**.
