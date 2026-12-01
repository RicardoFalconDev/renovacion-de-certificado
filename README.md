# Renovación de certificado

Prototipo navegable del flujo de renovación de certificado de FID by Lakaut.

**Recorrido:** Mis certificados → menú de tres puntos → Renovar certificado → biometría → validación de identidad → clave de firma → generación → certificado renovado.

Es una página estática (`index.html` + `assets/`), sin dependencias ni paso de build. La cámara de la biometría pide permiso al navegador; si se rechaza, "Tomar foto" igual avanza.

Para verla en local:

```bash
python3 -m http.server 8765
```

y abrir `http://localhost:8765`.
