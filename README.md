# La Pandilla

Página web estática hecha con HTML y CSS. No necesita instalar dependencias.

## Estructura

```text
KokosWeb/
├── index.html       # Página principal
├── css/
│   └── styles.css   # Estilos compartidos y diseño adaptable
├── imagenes/
│   └── README.md    # Guía para guardar las imágenes
├── miembros/
│   ├── alex.html    # Una página independiente por miembro
│   ├── lucia.html
│   ├── marcos.html
│   ├── paula.html
│   ├── dani.html
│   ├── sara.html
│   ├── javi.html
│   ├── nerea.html
│   └── README.md
└── README.md
```

## Cómo abrirla

Abre `index.html` en el navegador. También puedes usar la extensión Live Server de VS Code para actualizar la página automáticamente al guardar cambios.

## Cómo trabajar en equipo

Cada persona puede crear una rama y editar su propio archivo dentro de `miembros/`. Así, los cambios de cada perfil quedan separados y se pueden integrar mediante pull requests. Evitad editar el mismo archivo en varias ramas a la vez.

## Cómo personalizarla

Edita la página correspondiente dentro de `miembros/` para cambiar su descripción y anécdotas. Modifica `css/styles.css` para cambiar los estilos compartidos y `index.html` para editar la portada o el menú.

## Cómo añadir imágenes

Guarda las fotos en `imagenes/` y enlázalas desde el HTML usando rutas relativas, por ejemplo `imagenes/foto.jpg`. Consulta `imagenes/README.md` para ver recomendaciones de nombres y formatos.
