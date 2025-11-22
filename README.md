# Lista de Personajes - Vue 3

Aplicación que muestra una lista de personajes Pokemon utilizando Vue 3 Composition API y directivas.

## Instalación

Clona el repositorio:

```bash
git clone https://github.com/DevsataAlbo/lista_personajes_vue.git
cd lista_personajes_vue
```

Instala las dependencias:

```bash
npm install
```

## Ejecutar en desarrollo

```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:5173`

## Compilar para producción

```bash
npm run build
```

## Características

- Lista de 5 personajes Pokemon
- Cada personaje muestra: ID, Nombre y Descripción
- Diseño responsive con Bootstrap
- Animaciones al cargar las tarjetas
- Contador de total de personajes
- Efectos hover en las tarjetas

## Datos de Personajes

Los datos están almacenados en un array de objetos con la siguiente estructura:

```javascript
{
  id: "1",
  nombre: "Pikachu",
  descripcion: "Es un Pokémon de tipo eléctrico..."
}
```

### Personajes Incluidos

1. **Pikachu** - Pokémon tipo eléctrico
2. **Kakuna** - Pokémon tipo bicho/veneno en estado de capullo
3. **Beedrill** - Pokémon tipo bicho/veneno con aguijones
4. **Metapod** - Pokémon tipo bicho con coraza protectora
5. **Rattata** - Pokémon tipo normal muy adaptable

## Tecnologías

- Vue 3.4+ con Composition API
- Vite 5.0+ (build tool)
- Bootstrap 5.3.0
- JavaScript ES6+

## Estructura del Proyecto

```
Tarea 03/
├── index.html
├── package.json
├── vite.config.js
├── src/
│   ├── main.js
│   ├── App.vue
│   ├── style.css
│   └── components/
└── public/
```

## Conceptos Vue Implementados

- **script setup**: Sintaxis moderna de Composition API
- **v-for**: Iteración sobre el array de personajes
- **:key**: Identificador único para cada elemento de la lista
- **ref**: Datos reactivos
- **Interpolación**: Mostrar datos con {{ }}
- **Scoped styles**: Estilos específicos del componente
- **Computed property**: Contador de personajes (.length)

## Directivas Utilizadas

- `v-for`: Para recorrer el array de personajes
- `:key`: Para identificar únicamente cada personaje en el loop
- Interpolación de texto: `{{ personaje.nombre }}`, `{{ personaje.descripcion }}`
