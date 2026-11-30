# <h2 align="center">⚛️ II. CONCEPTOS BÁSICOS DE REACT</h2>
## 3. Componentes funcionales y props

3.1. **[¿Qué es un componente funcional?](#31-qué-es-un-componente-funcional)**
<br>3.2. **[Props: datos de entrada de solo lectura](#32-props-datos-de-entrada-de-solo-lectura)**
<br>3.3. **[Desestructuración de props](#33-desestructuración-de-props)**
<br>3.4. **[Valores por defecto](#34-valores-por-defecto)**
<br>3.5. **[La prop especial `children`](#35-la-prop-especial-children)**
<br>3.6. **[Composición de componentes](#36-composición-de-componentes)**
<br>3.7. **[Laboratorio práctico: componentes interactivos](#37-laboratorio-práctico-componentes-interactivos)**
<br>3.8. **[Ejercicio guiado: refactorizar el Login con props](#38-ejercicio-guiado-refactorizar-el-login-con-props)**
<br>3.9. **[Verificación](#39--verificación)**
<br>3.10. **[Solución de Problemas Comunes](#310--solución-de-problemas-comunes)**
<br>3.11. **[Recursos Adicionales](#311--recursos-adicionales)**

**<div align="center"><a href="step000.md">Curso React</a></div>**

---

### 📚 Explicación
> En el Paso 2 escribimos el JSX del `LoginView` completo. Pero si te fijas, **todo está en un solo componente**: el título, el formulario, el pie con las credenciales de prueba. Funciona, pero **no es reutilizable**: si mañana necesitas el mismo "pie con credenciales" en otra pantalla, tendrías que copiar y pegar el código.
>
> En este paso vamos a aprender **cómo un componente recibe datos desde afuera** mediante **props** (properties). Es el mecanismo que permite que un componente sea **configurable y reutilizable**. Vamos a:
> - Definir qué es un **componente funcional** (la forma moderna, con arrow functions).
> - Entender las **props** como argumentos de solo lectura.
> - **Desestructurar** las props para escribir código más limpio.
> - Usar **valores por defecto** cuando una prop no se envía.
> - Conocer la prop especial **`children`**, que permite envolver contenido.
> - Practicar con **ejemplos interactivos** antes de tocar el proyecto.
> - Refactorizar el `LoginView` para extraer `LoginHeader` y `LoginFooter` como componentes con props.

### Tecnologías principales

| Tecnología | Versión | Propósito en este paso |
| ---------- | ------- | ---------------------- |
| **React**  | 19.2.4  | Componentes funcionales y props |
| **Vite**   | 8.0.4   | HMR para ver los cambios en vivo |
| **JSX**    | (n/a)   | Sintaxis que ya conocemos del Paso 2 |

> ⚠️ **Nota MUY IMPORTANTE sobre el laboratorio (sección 3.7):**
> En los ejercicios 1, 2, 3 y 4 vas a **reemplazar temporalmente** el archivo `src/App.jsx` con código de ejemplo. Eso significa que **la app real (Login) dejará de verse** mientras hagas el laboratorio.
>
> Al terminar el **Ejercicio 4**, la sección **3.7.5** te dará el **código del `App.jsx` simplificado** para restaurarlo. **No olvides restaurarlo** antes de continuar con la sección 3.8.
>
> 📌 **Nota pedagógica:** En este paso, el `App.jsx` que usamos **solo renderiza `<LoginView />`**. Todavía **no tiene rutas, ni `Navbar`, ni `ProtectedRoute`**, porque esos conceptos los veremos en el **Paso 8 (React Router)** y **Paso 9 (Context)**. Iremos agregando complejidad **paso a paso**.

---

## 3.1. ¿Qué es un componente funcional?

#### 3.1.1. Recordatorio del Paso 1

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Un componente es una **función de JavaScript** que devuelve JSX. Ya vimos dos formas de declararlo:

```jsx
// Forma 1: function declaration (clásica)
function Saludo() {
  return <h1>Hola</h1>
}

// Forma 2: arrow function (moderna, la que usaremos en el proyecto)
const Saludo = () => {
  return <h1>Hola</h1>
}
```

#### 3.1.2. ¿Cuál usar en el proyecto?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; En tu proyecto (`react_node_express`) **todos los componentes usan arrow functions**:

```jsx
// src/views/common/LoadingSpinner.jsx (tu proyecto real)
const LoadingSpinner = () => {
  return (
    <div className="spinner-container">
      <div className="spinner"></div>
      <p>Cargando...</p>
    </div>
  )
}
export default LoadingSpinner
```

| Ventaja | Explicación |
| ------- | ----------- |
| **Consistencia** | Todos los componentes del proyecto usan el mismo estilo |
| **Snippet `rafce`** | La extensión de VS Code genera arrow functions automáticamente |
| **Más compacto** | `const X = () => ...` ocupa menos líneas que `function X() { ... }` |

#### 3.1.3. El componente más simple posible

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; ⚠️ **Este ejemplo reemplaza `App.jsx` temporalmente.** Modifica el archivo `src/App.jsx`:

```jsx
// src/App.jsx
import './App.css'

const Titulo = () => <h1>Curso React</h1>

function App() {
  return (
    <div>
      <Titulo />
    </div>
  )
}

export default App
```

> **Observa:** `Titulo` no tiene paréntesis de bloque (`{ }`) ni `return`. Es una **arrow function con retorno implícito**: cuando el cuerpo es una sola expresión, se puede omitir el `return` y las llaves. Esto es válido **solo si no hay lógica previa** (variables, hooks, etc.).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Guarda y mira el navegador. Verás `<h1>Curso React</h1>`.

> 🔙 **No olvides:** al terminar este ejemplo, restaura `App.jsx` con el código simplificado de la sección **3.7.5**.

**<div align="right"><a href="#3-componentes-funcionales-y-props">Volver</a></div>**

---

## 3.2. Props: datos de entrada de solo lectura

#### 3.2.1. ¿Qué son las props?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; **Props** (abreviatura de *properties*) son los **argumentos** que recibe un componente. Se pasan como **atributos** en JSX, exactamente igual que los atributos de HTML.

```jsx
<MiComponente nombre="María" edad={25} />
```

> En el ejemplo anterior, `MiComponente` recibe dos props: `nombre` (string) y `edad` (número). `edad` va entre llaves porque es un valor de JavaScript, no un string.

#### 3.2.2. ¿Cómo se leen las props dentro del componente?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; React **empaqueta todas las props en un solo objeto** y lo pasa como **primer argumento** de la función. Modifica `src/App.jsx`:

```jsx
// src/App.jsx
import './App.css'

const Saludo = (props) => {
  return (
    <div>
      <h1>Hola, {props.nombre}</h1>
      <p>Tienes {props.edad} años</p>
    </div>
  )
}

function App() {
  return (
    <div>
      <Saludo nombre="María" edad={25} />
      <Saludo nombre="Pedro" edad={30} />
      <Saludo nombre="Ana" edad={28} />
    </div>
  )
}

export default App
```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; **Resultado en el navegador:**

```
Hola, María
Tienes 25 años

Hola, Pedro
Tienes 30 años

Hola, Ana
Tienes 28 años
```

> **Observa:** un mismo componente (`Saludo`) se reutiliza **tres veces** con datos distintos.

#### 3.2.3. Tipos de valores que se pueden pasar como props

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Cualquier valor de JavaScript:

| Tipo | Sintaxis | Ejemplo |
| ---- | -------- | ------- |
| String | `prop="texto"` | `<Saludo nombre="María" />` |
| Número | `prop={25}` | `<Saludo edad={25} />` |
| Booleano | `prop={true}` o `prop` | `<Boton disabled />` |
| Objeto | `prop={{ clave: 'valor' }}` | `<Card datos={{ id: 1 }} />` |
| Array | `prop={[1, 2, 3]}` | `<Lista items={[1, 2, 3]} />` |
| Función | `prop={funcion}` | `<Boton onClick={handleClick} />` |

#### 3.2.4. Regla inquebrantable: las props son de **solo lectura**

```jsx
// ❌ INCORRECTO
const Saludo = (props) => {
  props.nombre = 'Otro'  // ⛔ Error
  return <h1>{props.nombre}</h1>
}
```

> React **congela** el objeto de props. Si necesitas que un valor cambie, lo haces con **estado** (`useState`), que veremos en el Paso 4.

**<div align="right"><a href="#3-componentes-funcionales-y-props">Volver</a></div>**

---

## 3.3. Desestructuración de props

#### 3.3.1. El problema con `props.nombre`, `props.edad`…

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Repetir `props.` cada vez es ruidoso. Solución: **desestructuración**.

```jsx
// Antes
const Saludo = (props) => <h1>Hola, {props.nombre}</h1>

// Después
const Saludo = ({ nombre }) => <h1>Hola, {nombre}</h1>
```

#### 3.3.2. Desestructuración de varias props

```jsx
const Tarjeta = ({ nombre, edad, ciudad }) => {
  return (
    <div className="tarjeta">
      <h2>{nombre}</h2>
      <p>Edad: {edad}</p>
      <p>Ciudad: {ciudad}</p>
    </div>
  )
}

// Uso:
<Tarjeta nombre="María" edad={25} ciudad="Bogotá" />
```

#### 3.3.3. Props que no siempre vienen: `?.`

```jsx
const Perfil = ({ usuario }) => {
  return <h2>{usuario?.nombre}</h2>
}
```

> **Ejemplo real:** `DashboardStats.jsx` usa `stats?.activeUsers || 0`.

**<div align="right"><a href="#3-componentes-funcionales-y-props">Volver</a></div>**

---

## 3.4. Valores por defecto

#### 3.4.1. El problema de las props opcionales

```jsx
const Boton = ({ texto }) => <button>{texto}</button>
<Boton />  // Renderiza: <button></button> (vacío)
```

#### 3.4.2. Solución moderna: `= valor` en la desestructuración

```jsx
const Boton = ({ texto = 'Enviar', tipo = 'button' }) => (
  <button type={tipo}>{texto}</button>
)

// Uso:
<Boton />                          {/* Enviar */}
<Boton texto="Guardar" />          {/* Guardar */}
<Boton texto="Cancelar" tipo="reset" />
```

> **Ejemplo real:** `AlertMessage.jsx` usa `({ type, message, onClose })` con valores por defecto.

**<div align="right"><a href="#3-componentes-funcionales-y-props">Volver</a></div>**

---

## 3.5. La prop especial `children`

#### 3.5.1. ¿Qué es `children`?

**`children`** es una prop **automática** que contiene **todo lo que va entre las etiquetas** de un componente.

```jsx
<MiComponente>
  <h1>Hola</h1>
  <p>Mundo</p>
</MiComponente>
```

#### 3.5.2. Ejemplo: `Card` reutilizable

```jsx
const Card = ({ children }) => {
  return <div className="card">{children}</div>
}

// Uso:
<Card>
  <h2>Tarjeta 1</h2>
  <p>Contenido</p>
</Card>

<Card>
  <h2>Tarjeta 2</h2>
  <ul>
    <li>Item A</li>
    <li>Item B</li>
  </ul>
</Card>
```

> **`Card` no sabe qué va a contener**. Solo renderiza lo que recibe entre etiquetas.

**<div align="right"><a href="#3-componentes-funcionales-y-props">Volver</a></div>**

---

## 3.6. Composición de componentes

#### 3.6.1. ¿Qué es componer?

Construir componentes grandes a partir de pequeños.

```jsx
const Avatar = ({ nombre }) => <div>{nombre[0]}</div>

const Usuario = ({ nombre, rol }) => (
  <div>
    <Avatar nombre={nombre} />
    <h4>{nombre}</h4>
    <p>{rol}</p>
  </div>
)
```

> **Árbol resultante:**
> ```
> Usuario
> └── Avatar
> ```

#### 3.6.2. Props que son funciones (callbacks)

```jsx
const Boton = ({ onClick, children }) => (
  <button onClick={onClick}>{children}</button>
)

function App() {
  const handleClick = () => alert('¡Clic!')
  return <Boton onClick={handleClick}>Haz clic</Boton>
}
```

> **Ejemplo real:** `DashboardHeader.jsx` recibe `onLogout` y `onTabChange`.

**<div align="right"><a href="#3-componentes-funcionales-y-props">Volver</a></div>**

---

## 3.7. Laboratorio práctico: componentes interactivos

> 🎯 **Objetivo:** experimentar con props en el navegador **antes** de tocar el proyecto real.
>
> ⚠️ **ADVERTENCIA:** Cada ejercicio **reemplaza por completo** `src/App.jsx`. Al terminar el **Ejercicio 4**, la sección **3.7.5** te dará el `App.jsx` simplificado para restaurar la app real.

### 3.7.1. Ejercicio 1: Saludo personalizado

```jsx
// src/App.jsx
import './App.css'

const Saludo = ({ nombre, profesion = 'Desarrollador', años = 1 }) => {
  return (
    <div style={{
      border: '2px solid #4a90e2',
      padding: '1rem',
      margin: '0.5rem 0',
      borderRadius: '8px',
      backgroundColor: '#f0f8ff'
    }}>
      <h2>👋 Hola, {nombre}</h2>
      <p>Profesión: <strong>{profesion}</strong></p>
      <p>Años de experiencia: <strong>{años}</strong></p>
    </div>
  )
}

function App() {
  return (
    <div style={{ padding: '2rem', fontFamily: 'sans-serif' }}>
      <h1>Laboratorio de Props</h1>
      <Saludo nombre="María" profesion="Ingeniera" años={5} />
      <Saludo nombre="Pedro" />
      <Saludo nombre="Ana" años={2} />
    </div>
  )
}

export default App
```

### 3.7.2. Ejercicio 2: Tarjeta con `children`

```jsx
// src/App.jsx
import './App.css'

const Tarjeta = ({ titulo, color = '#4a90e2', children }) => {
  return (
    <div style={{
      border: `2px solid ${color}`,
      borderRadius: '12px',
      overflow: 'hidden',
      margin: '1rem 0',
      maxWidth: '400px'
    }}>
      <header style={{
        backgroundColor: color,
        color: 'white',
        padding: '0.75rem 1rem',
        fontWeight: 'bold'
      }}>
        {titulo}
      </header>
      <div style={{ padding: '1rem' }}>
        {children}
      </div>
    </div>
  )
}

function App() {
  return (
    <div style={{ padding: '2rem', fontFamily: 'sans-serif' }}>
      <h1>Composición con children</h1>
      <Tarjeta titulo="Información Personal">
        <p><strong>Nombre:</strong> María</p>
      </Tarjeta>
      <Tarjeta titulo="Habilidades" color="#27ae60">
        <ul>
          <li>React</li>
          <li>Node.js</li>
        </ul>
      </Tarjeta>
    </div>
  )
}

export default App
```

### 3.7.3. Ejercicio 3: Lista con `.map()`

```jsx
// src/App.jsx
import './App.css'

const UsuarioCard = ({ usuario }) => {
  const { nombre, email, rol } = usuario
  return (
    <div style={{ border: '1px solid #ddd', padding: '1rem', margin: '0.5rem 0' }}>
      <h3>{nombre}</h3>
      <p>{email}</p>
      <span>{rol}</span>
    </div>
  )
}

function App() {
  const usuarios = [
    { id: 1, nombre: 'María', email: 'maria@example.com', rol: 'admin' },
    { id: 2, nombre: 'Pedro', email: 'pedro@example.com', rol: 'user' }
  ]

  return (
    <div style={{ padding: '2rem' }}>
      <h1>Lista de Usuarios</h1>
      {usuarios.map(u => (
        <UsuarioCard key={u.id} usuario={u} />
      ))}
    </div>
  )
}

export default App
```

### 3.7.4. Ejercicio 4: Props que son funciones

```jsx
// src/App.jsx
import './App.css'

const Boton = ({ onClick, children, color = '#4a90e2' }) => {
  return (
    <button
      onClick={onClick}
      style={{
        backgroundColor: color,
        color: 'white',
        border: 'none',
        padding: '0.5rem 1rem',
        borderRadius: '6px',
        cursor: 'pointer',
        marginRight: '0.5rem'
      }}
    >
      {children}
    </button>
  )
}

function App() {
  const handleSaludo = () => alert('¡Hola desde React!')
  const handleAlerta = () => alert('Alerta de seguridad')

  return (
    <div style={{ padding: '2rem', fontFamily: 'sans-serif' }}>
      <h1>Props como funciones (callbacks)</h1>
      <Boton onClick={handleSaludo}>Saludar</Boton>
      <Boton onClick={handleAlerta} color="#e74c3c">Alerta</Boton>
    </div>
  )
}

export default App
```

### 3.7.5. 🔙 Restaurar el `App.jsx` (versión simplificada del Paso 3)

> ⚠️ **MUY IMPORTANTE:** Después de los 4 ejercicios, restaura `App.jsx` con esta versión **simplificada** (solo renderiza `<LoginView />`). Las rutas, `Navbar` y `ProtectedRoute` llegan en el **Paso 8** y **Paso 9**.

```jsx
// src/App.jsx (versión simplificada del Paso 3)
import './App.css'
import './styles/common.css'
import LoginView from './views/auth/LoginView'

function App() {
  return (
    <div>
      <LoginView />
    </div>
  )
}

export default App
```

> **¿Por qué tan simple?** Porque en este punto del curso **todavía no hemos visto**:
> - **Rutas** (`Routes`, `Route`, `Navigate`) → **Paso 8**.
> - **`Navbar`** → **Paso 7**.
> - **`useAuth`** (con hooks) → **Paso 9**.
> - **`ProtectedRoute`** → **Paso 8**.

**<div align="right"><a href="#3-componentes-funcionales-y-props">Volver</a></div>**

---

## 3.8. Ejercicio guiado: refactorizar el Login con props

> 🎯 **Objetivo:** extraer **dos subcomponentes** del `LoginView` real (`LoginHeader` y `LoginFooter`) y analizar `AlertMessage`.
>
> ⚠️ **Antes de empezar:** asegúrate de haber restaurado `src/App.jsx` con el código simplificado de la sección **3.7.5**.

### 3.8.1. ¿Desde dónde se llama `LoginView.jsx`? — El flujo `main → App → LoginView`

```
main.jsx  →  App.jsx  →  LoginView.jsx
```

#### 3.8.1.1. `main.jsx` — El punto de entrada

```jsx
// src/main.jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App.jsx'
import './App.css'
import './styles/common.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>,
)
```

> **`main.jsx` NO menciona `LoginView`.** Solo `App`.

#### 3.8.1.2. `App.jsx` — El punto de montaje de las vistas

```jsx
// src/App.jsx (versión simplificada del Paso 3)
import './App.css'
import './styles/common.css'
import LoginView from './views/auth/LoginView'   // ← AQUÍ se importa

function App() {
  return (
    <div>
      <LoginView />                               {/* ← AQUÍ se usa */}
    </div>
  )
}

export default App
```

> **En el Paso 8 (React Router)**, `App.jsx` se convertirá en el **enrutador principal**.

#### 3.8.1.3. `LoginView.jsx` — La vista concreta

```jsx
// src/views/auth/LoginView.jsx (refactorizado)
import AlertMessage from '../common/AlertMessage'
import LoginHeader from './LoginHeader'
import LoginFooter from './LoginFooter'
import '../../styles/Login.css'

const LoginView = () => {
  return (
    <div className="login-container">
      <div className="login-card">
        <LoginHeader />
        {/* ... formulario visual ... */}
        <LoginFooter />
      </div>
    </div>
  )
}

export default LoginView
```

#### 3.8.1.4. Diagrama del árbol completo (en el Paso 3)

```
index.html
└── <div id="root">
    └── main.jsx
        └── <BrowserRouter>
            └── <App />                        ← App.jsx (simplificado)
                └── <LoginView />              ← LoginView.jsx
                    ├── <LoginHeader />
                    ├── <AlertMessage />
                    └── <LoginFooter />
```

#### 3.8.1.5. Regla de oro

| Archivo | ¿Qué hace? | ¿Qué importa? |
|---------|------------|---------------|
| **`main.jsx`** | Monta React en el DOM | `App.jsx`, `BrowserRouter` |
| **`App.jsx`** | Monta las vistas (en el Paso 3, solo `LoginView`) | `LoginView` |
| **`LoginView.jsx`** | Renderiza el formulario de login | Sus subcomponentes + hooks |
| **`LoginHeader.jsx`** | Renderiza el título del login | ❌ Nada (solo props) |
| **`LoginFooter.jsx`** | Renderiza el pie con credenciales | ❌ Nada (solo props) |

### 3.8.2. Analizar el `LoginView.jsx` (SOLO el JSX visual)

> ⚠️ **Nota:** En este paso **no vamos a mirar lógica** (`useState`, `onSubmit`, etc.), porque eso es el **Paso 4**. Solo vamos a mirar la **parte del JSX** que queremos extraer: el `header` y el `footer`.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Abre `src/views/auth/LoginView.jsx` y busca **dentro del `return`** las partes del `header` y el `footer`:

```jsx
// Dentro del return de LoginView.jsx (SOLO el JSX, sin la lógica)
<div className="login-header">
  <h1>Sistema de Información Web</h1>
  <p>Inicie sesión para continuar</p>
</div>

{/* ... formulario ... */}

<div className="login-footer">
  <p>Prueba con los usuarios de tu base de datos:</p>
  <p className="demo-credentials">
    <strong>Email:</strong> oliver@stone.com<br />
    <strong>Contraseña:</strong> [la que usaste para hashear]
  </p>
</div>
```

> **Problema:** el `login-header` y el `login-footer` son **JSX repetible**. Si mañana quieres reutilizarlos en `RegisterView`, tendrías que copiar y pegar. **Solución:** extraerlos como componentes con props.

### 3.8.3. Crear `LoginHeader.jsx`

```jsx
// src/views/auth/LoginHeader.jsx
const LoginHeader = ({ 
  titulo = 'Sistema de Información Web', 
  subtitulo = 'Inicie sesión para continuar' 
}) => {
  return (
    <div className="login-header">
      <h1>{titulo}</h1>
      <p>{subtitulo}</p>
    </div>
  )
}

export default LoginHeader
```

### 3.8.4. Crear `LoginFooter.jsx`

```jsx
// src/views/auth/LoginFooter.jsx
const LoginFooter = ({ 
  emailDemo = 'oliver@stone.com', 
  passwordDemo = '[la que usaste para hashear]' 
}) => {
  return (
    <div className="login-footer">
      <p>Prueba con los usuarios de tu base de datos:</p>
      <p className="demo-credentials">
        <strong>Email:</strong> {emailDemo}
        <br />
        <strong>Contraseña:</strong> {passwordDemo}
      </p>
    </div>
  )
}

export default LoginFooter
```

### 3.8.5. Analizar `AlertMessage.jsx` (solo props)

```jsx
// src/views/common/AlertMessage.jsx (tu proyecto real)
const AlertMessage = ({ type, message, onClose }) => {
  return (
    <div className={`alert alert-${type}`}>
      <span className="alert-message">{message}</span>
      {onClose && <button onClick={onClose}>×</button>}
    </div>
  )
}

export default AlertMessage
```

> **Análisis de props:**
> - `type` → **obligatoria** (color de la alerta)
> - `message` → **obligatoria** (texto a mostrar)
> - `onClose` → **opcional** (si no se envía, no aparece el botón ✕)

### 3.8.6. Refactorizar `LoginView.jsx` (Versión del Paso 3, sin hooks)

> ⚠️ **ATENCIÓN:** Para mantener la **progresión del curso**, en este paso eliminaremos temporalmente la lógica de autenticación (que usa `useState`, `useNavigate`, `useAuth`). El `LoginView` será **solo visual** por ahora. En el **Paso 4** le devolveremos la lógica con `useState`, y en el **Paso 8** con `useNavigate`.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Reemplaza `src/views/auth/LoginView.jsx` con **este código visual**:

```jsx
// src/views/auth/LoginView.jsx
import AlertMessage from '../common/AlertMessage'
import LoginHeader from './LoginHeader'
import LoginFooter from './LoginFooter'
import '../../styles/Login.css'

const LoginView = () => {
  // Simulamos un error estático para mostrar el AlertMessage
  const errorSimulado = 'Este es un mensaje de error de prueba'

  return (
    <div className="login-container">
      <div className="login-card">
        <LoginHeader />

        {/* Usamos AlertMessage con props estáticas para probarlo */}
        <AlertMessage 
          type="error" 
          message={errorSimulado} 
          onClose={() => alert('Cerrar alerta')}
        />

        <form className="login-form">
          <div className="form-group">
            <label htmlFor="email">Correo Electrónico</label>
            <input
              type="email"
              id="email"
              name="email"
              placeholder="usuario@ejemplo.com"
            />
          </div>

          <div className="form-group">
            <label htmlFor="password">Contraseña</label>
            <input
              type="password"
              id="password"
              name="password"
              placeholder="••••••••"
            />
          </div>

          <button type="button" className="login-button">
            Iniciar Sesión
          </button>
        </form>

        <LoginFooter />
      </div>
    </div>
  )
}

export default LoginView
```

### 3.8.7. Verificar que `main.jsx` esté correcto

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Abre `src/main.jsx` y confirma que tenga este contenido:

```jsx
// src/main.jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App.jsx'
import './App.css'
import './styles/common.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>,
)
```

### 3.8.8. Probar en el navegador

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Guarda los archivos y mira el navegador (`npm run dev`).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; **Lo que verás:**
- El login se ve **igual** que antes (mismos textos, mismos estilos).
- El `AlertMessage` aparece con un error de prueba.
- El header y el footer son ahora componentes separados.

> **Si la pantalla sigue en blanco**, revisa la sección **3.10.9** (Checklist de pantalla en blanco).

**<div align="right"><a href="#3-componentes-funcionales-y-props">Volver</a></div>**

---

## 3.9. ✅ Verificación

#### 3.9.1. Iniciar el servidor

```bash
npm run dev
```

#### 3.9.2. Resultado esperado en el navegador

✅ La app muestra `LoginView` (gracias a `App.jsx` restaurado)
<br>✅ El login se ve con fondo morado y la tarjeta blanca
<br>✅ El `AlertMessage` aparece en rojo con el mensaje de prueba
<br>✅ La consola del navegador (F12) **no muestra errores**
<br>✅ Los archivos `LoginHeader.jsx` y `LoginFooter.jsx` existen y se importan correctamente

#### 3.9.3. Checklist de comprensión

✅ Sé qué es un componente funcional
<br>✅ Sé qué son las props y cómo se pasan
<br>✅ Sé desestructurar props
<br>✅ Sé poner valores por defecto
<br>✅ Sé qué es `children`
<br>✅ Sé componer componentes
<br>✅ Sé pasar funciones como props
<br>✅ Entiendo el flujo `main.jsx → App.jsx → LoginView.jsx`

**<div align="right"><a href="#3-componentes-funcionales-y-props">Volver</a></div>**

---

## 3.10. 🚨 Solución de problemas comunes

#### 3.10.1. Error: `Cannot read properties of undefined (reading 'X')`

**Solución:** Usa `?.` o valores por defecto:

```jsx
const Perfil = ({ usuario = {} }) => <h2>{usuario?.nombre}</h2>
```

#### 3.10.2. Warning: `Each child in a list should have a unique "key" prop`

**Solución:** Usa el ID del dato:

```jsx
{usuarios.map(u => <UsuarioCard key={u.id} usuario={u} />)}
```

#### 3.10.3. El componente no se actualiza al cambiar una prop

**Solución:** No mutes props. Crea objetos nuevos con spread:

```jsx
<Perfil usuario={{ ...usuario, nombre: 'Pedro' }} />
```

#### 3.10.4. `children` no se renderiza

**Solución:** Incluye `{children}` en el JSX:

```jsx
const Card = ({ children }) => <div className="card">{children}</div>
```

#### 3.10.5. `defaultProps` no funciona en React 19

**Solución:** Usa valores por defecto en la desestructuración:

```jsx
const Boton = ({ texto = 'Enviar' }) => <button>{texto}</button>
```

#### 3.10.6. La función `onClick` se ejecuta al cargar

**Solución:** Pasa la **referencia**, no la invoques:

```jsx
<Boton onClick={handleClick} />        {/* ✅ */}
<Boton onClick={handleClick()} />      {/* ❌ */}
```

#### 3.10.7. La app "desaparece" después del laboratorio

**Solución:** Vuelve a la sección **3.7.5** y restaura el `App.jsx` simplificado.

#### 3.10.8. ⚠️ Pantalla en blanco: `useAuth is not a function`

**Problema:** El archivo `useAuth.js` está vacío o no existe. (¡Era tu caso!)

**Solución:** En el **Paso 3**, el `LoginView` es **solo visual** y **no importa `useAuth`**. Si tienes ese import, elimínalo. La autenticación real la veremos en el **Capítulo III**.

#### 3.10.9. ⚠️ Checklist completo de "pantalla en blanco"

Si la app no carga, revisa **en este orden**:

| # | Archivo | ¿Qué verificar? |
|---|---------|-----------------|
| 1 | `src/main.jsx` | ¿Tiene `<BrowserRouter>` envolviendo `<App />`? |
| 2 | `src/main.jsx` | ¿Importa `App` desde `./App.jsx`? |
| 3 | `src/App.jsx` | ¿Importa `LoginView` desde `./views/auth/LoginView`? |
| 4 | `src/App.jsx` | ¿Renderiza `<LoginView />` dentro del `return`? |
| 5 | `src/views/auth/LoginView.jsx` | ¿Tiene `import LoginHeader from './LoginHeader'`? |
| 6 | `src/views/auth/LoginView.jsx` | ¿Tiene `import LoginFooter from './LoginFooter'`? |
| 7 | `src/views/auth/LoginView.jsx` | ¿Tiene `import AlertMessage from '../common/AlertMessage'`? |
| 8 | `src/views/auth/LoginView.jsx` | ¿Tiene `import '../../styles/Login.css'`? |
| 9 | `src/views/common/AlertMessage.jsx` | ¿Existe el archivo? |
| 10 | `src/views/auth/LoginHeader.jsx` | ¿Existe el archivo? |
| 11 | `src/views/auth/LoginFooter.jsx` | ¿Existe el archivo? |
| 12 | Consola del navegador (F12) | ¿Qué error específico aparece? |

> 💡 **Tip:** Abre la consola del navegador (`F12` → pestaña **Console**) y mira el **primer error en rojo**. Ese error te dice **exactamente** qué import falta o qué componente no está definido.

**<div align="right"><a href="#3-componentes-funcionales-y-props">Volver</a></div>**

---

## 3.11. 📚 Recursos adicionales

- [React — Pasar props a un componente](https://es.react.dev/learn/passing-props-to-a-component)
- [React — Composición vs herencia](https://es.react.dev/learn/composition-vs-inheritance)
- [MDN — Desestructuración de objetos](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [MDN — Optional chaining (`?.`)](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Optional_chaining)

---

<div align="center">
  <table border="0">
    <tr>      
      <td align="center">2. <a href="step202.md">JSX: HTML dentro de JavaScript</a></td>
      <td align="center"><a href="step00.md">Curso React</a></td>
      <td align="center">4. <a href="step204.md">Estado con useState</a></td>
    </tr>
  </table>
</div>

---
