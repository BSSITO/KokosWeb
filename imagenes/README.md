# Carpeta de imágenes

Guarda aquí las imágenes que usarás en la página.

## Recomendaciones

- Usa nombres descriptivos y sin espacios, por ejemplo `alex-perfil.jpg`.
- Preferiblemente usa `.jpg`, `.png`, `.webp` o `.svg`.
- Evita nombres con caracteres especiales o tildes.
- Guarda una copia optimizada para web para que la página cargue rápido.

## Cómo enlazar una imagen

Desde `index.html`:

```html
<img src="imagenes/alex-perfil.jpg" alt="Alex" />
```

Desde una página dentro de `miembros/`, añade `../` porque estás un nivel más abajo:

```html
<img src="../imagenes/alex-perfil.jpg" alt="Alex" />
```
