# 🎉 Amigo Secreto - Secret Friend App

Una aplicación web interactiva para sortear amigos secretos de manera fácil y divertida.

## 📋 Características

- ✅ Agregar nombres de amigos a la lista
- ✅ Validación de nombres (no vacíos, no duplicados)
- ✅ Sorteo aleatorio de amigo secreto
- ✅ Interfaz moderna y responsive
- ✅ Soporte para teclado (Enter para agregar)

## 🚀 Cómo usar

1. Escribe el nombre de un amigo en el campo de texto
2. Haz clic en "Añadir" o presiona Enter
3. Repite para agregar más amigos
4. Haz clic en "Sortear amigo" para seleccionar aleatoriamente

## 🛠️ Tecnologías utilizadas

- HTML5
- CSS3 (con variables CSS y Flexbox)
- JavaScript (ES6+)
- Google Fonts (Inter y Merriweather)

## 📁 Estructura del proyecto

```
amigo-secreto/
├── index.html          # Estructura principal
├── style.css           # Estilos y diseño
├── app.js             # Lógica de la aplicación
├── assets/            # Imágenes y recursos
└── README.md          # Documentación
```

## 🎯 Funcionalidades del código

### JavaScript (app.js)
- `agregarAmigo()`: Añade nombres a la lista con validaciones
- `actualizarListaAmigos()`: Actualiza la visualización de la lista
- `sortearAmigo()`: Realiza el sorteo aleatorio
- Event listener para tecla Enter

### Validaciones implementadas
- Nombres no pueden estar vacíos
- No se permiten nombres duplicados
- Debe haber al menos un amigo para sortear

## 🌐 Demo

Abre `index.html` en tu navegador web favorito para probar la aplicación.

---

Desarrollado como parte del aprendizaje de JavaScript y programación web.
