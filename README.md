# Prueba Técnica Frontend - The Simpsons Characters

## 📋 Descripción del Reto

Desarrollar una aplicación web utilizando Next.js (App Router) que consuma la API de The Simpsons y muestre información de 10 personajes en formato de tarjetas (cards).

### Objetivos Específicos

1. **Consumir API**: Realizar peticiones a `https://thesimpsonsapi.com/` para obtener información de personajes
2. **Renderizar Cards**: Mostrar 10 personajes en tarjetas individuales con diseño responsivo
3. **Mostrar Información**: Cada card debe incluir:
   - Imagen del personaje
   - Nombre del personaje
   - Estado vital (badge que indique si está vivo o no basado en el campo `status`)
   - Todas las frases del personaje en badges individuales

## 🚀 Instalación y Ejecución

```bash
# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm run dev
```

La aplicación estará disponible en `http://localhost:3000`

## 📁 Estructura del Proyecto

```
simpsons-frontend-test/

├── app/
│   ├── page.tsx          # TODO: Implementar lógica principal
│   ├── layout.tsx        # Layout configurado
│   └── globals.css       # Estilos globales
├── components/
│   └── CharacterCard.tsx # TODO: Crear componente de card
├── services/
│   └── api.ts           # TODO: Implementar llamadas a API
├── types/
│   └── character.ts     # TODO: Definir interfaces TypeScript
└── store/
│   └── useCharactersStore.ts # TODO: Implementar store con Zustand
├── public/                   # Recursos estáticos
├── package.json
├── tsconfig.json
├── tailwind.config.ts
└── next.config.js
```

## Tareas a Completar (TODOs)

El proyecto viene pre-configurado. Solo debes resolver los siguientes TODOs marcados en los archivos:

### 1. `src/types/character.ts`
- [ ] Definir la interfaz `Character` con todos los campos necesarios de la API
- [ ] Tipar correctamente `status`, `quotes`, `name`, `image`, etc.

### 2. `src/services/api.ts`
- [ ] Implementar la función `fetchCharacters()` usando Axios
- [ ] Manejar errores apropiadamente
- [ ] Retornar tipo `Character[]`

### 3. `src/store/useCharactersStore.ts`
- [ ] Configurar Zustand/Redux store para manejar el estado de personajes
- [ ] Implementar acciones: `setCharacters`, `loading`, `error`

### 4. `src/components/CharacterCard.tsx`
- [ ] Crear componente funcional con TypeScript
- [ ] Recibir props del tipo `Character`
- [ ] Renderizar imagen, nombre, status badge y quotes badges
- [ ] Aplicar estilos con Tailwind CSS
- [ ] Diseño responsivo

### 5. `src/app/page.tsx`
- [ ] Consumir el API al montar el componente
- [ ] Utilizar el store de Zustand
- [ ] Renderizar grid de 10 personajes usando `CharacterCard`
- [ ] Implementar estados de loading y error
- [ ] Aplicar diseño responsivo con Tailwind

## 📊 Criterios de Evaluación

### 1. Arquitectura y Organización (25%)
- Separación correcta de responsabilidades
- Uso apropiado de la estructura de carpetas
- Componentes reutilizables y bien definidos

### 2. TypeScript (20%)
- Tipado correcto de interfaces y tipos
- Sin uso de `any` innecesario
- Props correctamente tipadas

### 3. Manejo de Estado (20%)
- Correcta implementación de Zustand
- Flujo de datos claro y predecible
- Manejo de estados asíncronos (loading, error, success)

### 4. UI/UX y Responsividad (20%)
- Diseño limpio y profesional
- Correcta aplicación de Tailwind CSS
- Responsive design (mobile, tablet, desktop)
- Accesibilidad básica (alt en imágenes, contraste)

### 5. Código Limpio (15%)
- Código legible y bien formateado
- Nombres descriptivos de variables y funciones
- Comentarios donde sea necesario
- Sin código duplicado

## ⏱️ Duración Estimada

**40 minutos máximo**

## 📦 Entrega

1. Completar todos los TODOs POSIBLES dato el tiempo estimado.
2. Asegurar que `npm run dev` funciona sin errores
3. Verificar que se muestran correctamente los 10 personajes

## 🎁 Bonus (Opcional)

Si completas la prueba antes de tiempo, puedes agregar:

- 🔍 **Búsqueda**: Input para filtrar personajes por nombre
- ⭐ **Favoritos**: Sistema para marcar personajes como favoritos (usar localStorage)
- 🎨 **Animaciones**: Transiciones suaves al cargar las cards
- ♿ **Accesibilidad**: Navegación por teclado, ARIA labels
- 🧪 **Testing**: Tests unitarios con React Testing Library
- 📱 **PWA**: Configurar como Progressive Web App
- 🎭 **Modal**: Click en card para ver detalles completos del personaje

## 📚 Recursos Útiles

- [The Simpsons API Docs](https://thesimpsonsapi.com/#docs)
- [Next.js App Router](https://nextjs.org/docs/app)
- [Zustand Documentation](https://docs.pmnd.rs/zustand/getting-started/introduction)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Axios](https://axios-http.com/docs/intro)

## 🔍 Endpoint de la API

```
GET https://api.sampleapis.com/simpsons/characters
```

Retorna un array de personajes con la siguiente estructura. Ejemplo:

```json
{
  "name": "Homer Simpson",
  "normalized_name": "homer-simpson",
  "gender": "Male",
  "status": "Alive",
  "occupation": "Nuclear Safety Inspector",
  "first_appearance": "Good Night",
  "voiced_by": "Dan Castellaneta",
  "image": "https://...",
  "quotes": ["D'oh!", "Mmm... donuts"]
}
```

## ❓ Preguntas Frecuentes

**¿Puedo usar otras librerías?**
No. El proyecto ya viene con las dependencias necesarias instaladas. Solo puedes cambiar entre Zustand y Redux.

**¿Puedo modificar la estructura de carpetas?**
No. La estructura está definida para evaluar tu capacidad de trabajar con proyectos ya establecidos.

**¿Qué hago si la API no responde?**
Implementa un manejo de errores apropiado y muestra un mensaje al usuario.

**¿Debo hacer commits durante el desarrollo?**
No es obligatorio para esta prueba, pero es una buena práctica.

---

**¡Buena suerte! 🎉**

Si tienes dudas sobre los requisitos, por favor pregunta antes de comenzar.
