# <h2 align="center">⚛️ II. CONCEPTOS BÁSICOS DE REACT</h2>
## 4. Estado con `useState`

4.1. **[¿Qué es el estado?](#41-qué-es-el-estado)**
<br>4.2. **[La función `useState`: sintaxis y retorno](#42-la-función-usestate-sintaxis-y-retorno)**
<br>4.3. **[Actualizar el estado y re-renderizado](#43-actualizar-el-estado-y-re-renderizado)**
<br>4.4. **[Estado con objetos y arrays (spread operator)](#44-estado-con-objetos-y-arrays-spread-operator)**
<br>4.5. **[Actualización funcional (`prevState`)](#45-actualización-funcional-prevstate)**
<br>4.6. **[Reglas de los hooks](#46-reglas-de-los-hooks)**
<br>4.7. **[Laboratorio práctico: componentes interactivos](#47-laboratorio-práctico-componentes-interactivos)**
<br>4.8. **[Ejercicio guiado: darle vida al Login](#48-ejercicio-guiado-darle-vida-al-login)**
<br>4.9. **[Verificación](#49--verificación)**
<br>4.10. **[Solución de Problemas Comunes](#410--solución-de-problemas-comunes)**
<br>4.11. **[Recursos Adicionales](#411--recursos-adicionales)**

**<div align="center"><a href="step000.md">Curso React</a></div>**

---

### 📚 Explicación
> En el Paso 3 aprendimos a pasar datos a los componentes usando **props**. Pero las props tienen una limitación enorme: **son de solo lectura** y **fluyen en una sola dirección** (de padre a hijo). Si el usuario escribe en un `<input>`, React no se entera por sí solo.
>
> Para que un componente **recuerde** información a lo largo del tiempo (como lo que el usuario escribe en un formulario) y **reaccione** a los cambios, necesitamos el **estado** (`state`). El estado es la **memoria privada** de un componente.
>
> En este paso vamos a:
> - Entender qué es el estado y en qué se diferencia de las props.
> - Aprender a usar el hook `useState`.
> - Ver cómo React **re-renderiza** la pantalla cuando el estado cambia.
> - Practicar con **ejemplos interactivos**.
> - Aplicar `useState` al `LoginView` para capturar lo que el usuario escribe y mostrar errores.

### Tecnologías principales

| Tecnología | Versión | Propósito en este paso |
| ---------- | ------- | ---------------------- |
| **React**  | 19.2.4  | Hook `useState` |
| **Vite**   | 8.0.4   | HMR para ver los cambios en vivo |

> ⚠️ **Nota pedagógica:** En este paso **volveremos a usar la lógica real** en el `LoginView`, pero **simulada**. Todavía no conectaremos con el backend (eso es el Capítulo III) ni usaremos `useNavigate` (eso es el Paso 8). El objetivo es que el formulario **reaccione** a lo que el usuario escribe.

---

## 4.1. ¿Qué es el estado?

#### 4.1.1. Props vs Estado

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Imagina que un componente es un **reproductor de música**:
- Las **props** son el **CD que le insertas**: viene de afuera y el reproductor no puede cambiar su contenido.
- El **estado** es el **volumen actual**: el reproductor lo guarda en su memoria y lo puede cambiar cuando el usuario gira la perilla.

| Característica | Props | Estado (`useState`) |
| -------------- | ----- | ------------------- |
| ¿Quién lo define? | El componente padre | El propio componente |
| ¿Se puede modificar? | ❌ No (solo lectura) | ✅ Sí (con la función `set`) |
| ¿Provoca re-renderizado? | ✅ Sí (si el padre cambia) | ✅ Sí (al usar la función `set`) |

#### 4.1.2. ¿Por qué necesitamos el estado?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Si queremos que un contador aumente al hacer clic, necesitamos "recordar" el valor actual. Una variable normal (`let contador = 0`) **no funciona**, porque React no se entera cuando cambia y no vuelve a dibujar la pantalla.

```jsx
// ❌ Esto NO funciona en React
let contador = 0
const incrementar = () => {
  contador = contador + 1 // La pantalla no se actualiza
}
```

**<div align="right"><a href="#4-estado-con-usestate">Volver</a></div>**

---

## 4.2. La función `useState`: sintaxis y retorno

#### 4.2.1. Importar el hook

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Para usar el estado, primero debemos importar el hook `useState` desde React:

```jsx
import { useState } from 'react'
```

#### 4.2.2. La sintaxis básica

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; `useState` recibe **un valor inicial** y devuelve un **array con dos elementos**:

```jsx
const [valor, setValor] = useState(valorInicial)
```

1. **`valor`**: el valor actual del estado.
2. **`setValor`**: una función para actualizar el valor.
3. **`valorInicial`**: el dato con el que arranca (número, string, booleano, objeto, etc.).

#### 4.2.3. Ejemplo simple: un contador

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Modifica `src/App.jsx`:

```jsx
// src/App.jsx
import { useState } from 'react'
import './App.css'

function App() {
  // Declaramos el estado 'contador' con valor inicial 0
  const [contador, setContador] = useState(0)

  return (
    <div style={{ padding: '2rem', textAlign: 'center' }}>
      <h1>Contador: {contador}</h1>
      <button onClick={() => setContador(contador + 1)}>
        Sumar +1
      </button>
    </div>
  )
}

export default App
```

> **Observa:** cuando haces clic en el botón, se ejecuta `setContador(contador + 1)`. React detecta el cambio de estado y **vuelve a renderizar** el componente, mostrando el nuevo valor en el `<h1>`.

**<div align="right"><a href="#4-estado-con-usestate">Volver</a></div>**

---

## 4.3. Actualizar el estado y re-renderizado

#### 4.3.1. La función `set` es asíncrona

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Cuando llamas a `setContador`, React **no cambia el valor inmediatamente**. Lo que hace es **programar** una actualización y volver a renderizar el componente. Por eso, si intentas leer el valor justo después de actualizarlo, verás el valor anterior:

```jsx
const handleClick = () => {
  setContador(contador + 1)
  console.log(contador) // ⚠️ Muestra el valor ANTERIOR, no el nuevo
}
```

#### 4.3.2. Cada `set` provoca un re-renderizado

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Cada vez que el estado cambia, la función del componente se vuelve a ejecutar **desde el principio**, pero `useState` recuerda el valor actualizado.

> **Importante:** el estado **persiste** entre renderizados, pero se **reinicia** si el componente se desmonta (se quita de la pantalla).

**<div align="right"><a href="#4-estado-con-usestate">Volver</a></div>**

---

## 4.4. Estado con objetos y arrays (spread operator)

#### 4.4.1. El problema de mutar el estado

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; React compara el estado anterior y el nuevo **por referencia**. Si mutas un objeto (o array) directamente, React **no detecta el cambio**:

```jsx
// ❌ Mal: mutación directa
const [usuario, setUsuario] = useState({ nombre: 'Ana', edad: 25 })
const cambiarEdad = () => {
  usuario.edad = 26 // React no re-renderiza
  setUsuario(usuario)
}
```

#### 4.4.2. La solución: crear un objeto nuevo con spread

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Usa el **spread operator** (`...`) para crear una **copia** del objeto y modificar solo la propiedad que necesitas:

```jsx
// ✅ Bien: crear un objeto nuevo
const cambiarEdad = () => {
  setUsuario({
    ...usuario, // copia todas las propiedades
    edad: 26    // sobrescribe solo 'edad'
  })
}
```

#### 4.4.3. Ejemplo práctico: formulario simple

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Modifica `src/App.jsx`:

```jsx
// src/App.jsx
import { useState } from 'react'
import './App.css'

function App() {
  const [formData, setFormData] = useState({
    nombre: '',
    email: ''
  })

  const handleChange = (e) => {
    const { name, value } = e.target
    setFormData({
      ...formData,
      [name]: value // propiedad dinámica
    })
  }

  return (
    <div style={{ padding: '2rem' }}>
      <h1>Formulario</h1>
      <div>
        <label>Nombre: </label>
        <input
          type="text"
          name="nombre"
          value={formData.nombre}
          onChange={handleChange}
        />
      </div>
      <div>
        <label>Email: </label>
        <input
          type="email"
          name="email"
          value={formData.email}
          onChange={handleChange}
        />
      </div>
      <pre>{JSON.stringify(formData, null, 2)}</pre>
    </div>
  )
}

export default App
```

> **`[name]: value`** es una **propiedad computada**. Si `name` es `"nombre"`, se crea la propiedad `nombre` con el valor que el usuario escribió.

**<div align="right"><a href="#4-estado-con-usestate">Volver</a></div>**

---

## 4.5. Actualización funcional (`prevState`)

#### 4.5.1. El problema con múltiples actualizaciones seguidas

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Si llamas a la función `set` varias veces en la misma ejecución, React **agrupa** las actualizaciones y usa el mismo valor base, lo que produce resultados inesperados:

```jsx
// ❌ Incorrecto
const incrementarTresVeces = () => {
  setContador(contador + 1)
  setContador(contador + 1)
  setContador(contador + 1)
  // Resultado: solo suma 1 (no 3)
}
```

#### 4.5.2. La solución: función de actualización

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Pasa una **función** a `set` en lugar de un valor. React te da el **estado anterior** (`prev`) como argumento:

```jsx
// ✅ Correcto
const incrementarTresVeces = () => {
  setContador(prev => prev + 1)
  setContador(prev => prev + 1)
  setContador(prev => prev + 1)
  // Resultado: suma 3
}
```

> **Regla:** cuando el nuevo estado **depende del anterior**, usa siempre la función de actualización (`prev => ...`). Es más seguro y evita bugs.

**<div align="right"><a href="#4-estado-con-usestate">Volver</a></div>**

---

## 4.6. Reglas de los hooks

#### 4.6.1. Regla 1: solo en el nivel superior

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Los hooks **no pueden** estar dentro de condicionales (`if`), bucles (`for`) o funciones anidadas:

```jsx
// ❌ Incorrecto
if (condicion) {
  const [estado, setEstado] = useState(0) // ¡Error!
}

// ✅ Correcto
const [estado, setEstado] = useState(0)
if (condicion) {
  // hacer algo con 'estado'
}
```

#### 4.6.2. Regla 2: solo en componentes funcionales o en custom hooks

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Los hooks solo pueden usarse en componentes funcionales (como `App`, `LoginView`) o en **hooks personalizados** (como `useAuth`, `useUsers`). Nunca en funciones normales.

**<div align="right"><a href="#4-estado-con-usestate">Volver</a></div>**

---

## 4.7. Laboratorio práctico: componentes interactivos

> 🎯 **Objetivo:** experimentar con `useState` en el navegador **antes** de tocar el proyecto real.
>
> ⚠️ **ADVERTENCIA:** Cada ejercicio **reemplaza por completo** `src/App.jsx`. Al terminar el **Ejercicio 3**, la sección **4.7.4** te dará el `App.jsx` simplificado para restaurar la app real.

### 4.7.1. Ejercicio 1: Contador con límites

```jsx
// src/App.jsx
import { useState } from 'react'
import './App.css'

function App() {
  const [contador, setContador] = useState(0)

  const sumar = () => {
    if (contador < 10) setContador(contador + 1)
  }

  const restar = () => {
    if (contador > 0) setContador(contador - 1)
  }

  return (
    <div style={{ padding: '2rem', textAlign: 'center' }}>
      <h1>Contador: {contador}</h1>
      <button onClick={restar} disabled={contador === 0}>-</button>
      <button onClick={sumar} disabled={contador === 10}>+</button>
    </div>
  )
}

export default App
```

### 4.7.2. Ejercicio 2: Toggle (mostrar / ocultar)

```jsx
// src/App.jsx
import { useState } from 'react'
import './App.css'

function App() {
  const [visible, setVisible] = useState(true)

  return (
    <div style={{ padding: '2rem' }}>
      <button onClick={() => setVisible(!visible)}>
        {visible ? 'Ocultar' : 'Mostrar'} mensaje
      </button>

      {visible && (
        <p style={{ marginTop: '1rem', color: 'green' }}>
          ¡Este es un mensaje secreto!
        </p>
      )}
    </div>
  )
}

export default App
```

> **`{visible && (...)}`** es un patrón de **renderizado condicional**: si `visible` es `true`, se muestra el `<p>`. Lo veremos en detalle en el Paso 7.

### 4.7.3. Ejercicio 3: Formulario controlado (el más importante)

```jsx
// src/App.jsx
import { useState } from 'react'
import './App.css'

function App() {
  const [formData, setFormData] = useState({
    nombre: '',
    email: ''
  })

  const handleChange = (e) => {
    const { name, value } = e.target
    setFormData(prev => ({
      ...prev,
      [name]: value
    }))
  }

  const handleSubmit = (e) => {
    e.preventDefault()
    alert(`Nombre: ${formData.nombre}\nEmail: ${formData.email}`)
  }

  return (
    <div style={{ padding: '2rem' }}>
      <h1>Formulario Controlado</h1>
      <form onSubmit={handleSubmit}>
        <div>
          <label>Nombre: </label>
          <input
            type="text"
            name="nombre"
            value={formData.nombre}
            onChange={handleChange}
          />
        </div>
        <div style={{ marginTop: '1rem' }}>
          <label>Email: </label>
          <input
            type="email"
            name="email"
            value={formData.email}
            onChange={handleChange}
          />
        </div>
        <button type="submit" style={{ marginTop: '1rem' }}>
          Enviar
        </button>
      </form>
    </div>
  )
}

export default App
```

> **Observa:** el `value` del input está atado al estado (`formData.nombre`), y el `onChange` actualiza ese estado. Esto es un **formulario controlado**: React es el dueño del valor del input.

### 4.7.4. 🔙 Restaurar el `App.jsx` (versión simplificada del Paso 4)

> ⚠️ **MUY IMPORTANTE:** Después de los 3 ejercicios, restaura `App.jsx` con esta versión simplificada (solo renderiza `<LoginView />`).

```jsx
// src/App.jsx (versión simplificada del Paso 4)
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

**<div align="right"><a href="#4-estado-con-usestate">Volver</a></div>**

---

## 4.8. Ejercicio guiado: darle vida al Login

> 🎯 **Objetivo:** aplicar `useState` al `LoginView` para que:
> 1. El usuario pueda escribir en los inputs.
> 2. El formulario muestre un error si los campos están vacíos.
> 3. El formulario simule un login exitoso (sin backend todavía).

### 4.8.1. Refactorizar `LoginView.jsx`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Reemplaza `src/views/auth/LoginView.jsx` con este código **completo** (que ya incluye `useState`):

```jsx
// src/views/auth/LoginView.jsx
import { useState } from 'react'
import AlertMessage from '../common/AlertMessage'
import LoginHeader from './LoginHeader'
import LoginFooter from './LoginFooter'
import '../../styles/Login.css'

const LoginView = () => {
  // 1. Estado para los campos del formulario
  const [credentials, setCredentials] = useState({
    email: '',
    password: ''
  })

  // 2. Estado para el mensaje de error
  const [error, setError] = useState('')

  // 3. Estado para simular carga (se usará en el Capítulo III)
  const [loading, setLoading] = useState(false)

  // Manejar el cambio en los inputs
  const handleChange = (e) => {
    const { name, value } = e.target
    setCredentials(prev => ({
      ...prev,
      [name]: value
    }))
    // Si había un error, lo limpiamos al escribir
    if (error) setError('')
  }

  // Manejar el envío del formulario
  const handleSubmit = (e) => {
    e.preventDefault()

    // Validación básica
    if (!credentials.email || !credentials.password) {
      setError('Por favor complete todos los campos')
      return
    }

    // Simulamos el login (sin backend)
    setLoading(true)
    setTimeout(() => {
      setLoading(false)
      if (credentials.email === 'admin@test.com' && credentials.password === '123456') {
        alert('¡Login exitoso! (simulado)')
      } else {
        setError('Credenciales incorrectas. Usa admin@test.com / 123456')
      }
    }, 1000)
  }

  return (
    <div className="login-container">
      <div className="login-card">
        <LoginHeader />

        {/* Mostrar alerta solo si hay error */}
        {error && (
          <AlertMessage 
            type="error" 
            message={error} 
            onClose={() => setError('')}
          />
        )}

        <form onSubmit={handleSubmit} className="login-form">
          <div className="form-group">
            <label htmlFor="email">Correo Electrónico</label>
            <input
              type="email"
              id="email"
              name="email"
              value={credentials.email}
              onChange={handleChange}
              placeholder="usuario@ejemplo.com"
              disabled={loading}
              autoComplete="off"
            />
          </div>

          <div className="form-group">
            <label htmlFor="password">Contraseña</label>
            <input
              type="password"
              id="password"
              name="password"
              value={credentials.password}
              onChange={handleChange}
              placeholder="••••••••"
              disabled={loading}
              autoComplete="off"
            />
          </div>

          <button 
            type="submit" 
            className="login-button"
            disabled={loading}
          >
            {loading ? 'Iniciando sesión...' : 'Iniciar Sesión'}
          </button>
        </form>

        <LoginFooter />
      </div>
    </div>
  )
}

export default LoginView
```

### 4.8.2. Análisis línea por línea

| Línea | ¿Qué hace? |
| ----- | ---------- |
| `const [credentials, setCredentials] = useState({ email: '', password: '' })` | Declara el estado del formulario con dos campos vacíos |
| `const [error, setError] = useState('')` | Declara el estado del mensaje de error |
| `const [loading, setLoading] = useState(false)` | Declara el estado de carga (para deshabilitar el botón) |
| `setCredentials(prev => ({ ...prev, [name]: value }))` | Actualiza el campo específico sin borrar el otro |
| `if (error) setError('')` | Limpia el error cuando el usuario empieza a escribir |
| `value={credentials.email}` | Ata el valor del input al estado (formulario controlado) |
| `disabled={loading}` | Deshabilita los inputs y el botón mientras se "carga" |
| `{error && <AlertMessage ... />}` | Renderiza la alerta **solo si hay error** |

### 4.8.3. Probar en el navegador

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; Guarda el archivo y mira el navegador (`npm run dev`).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ● &nbsp; **Lo que verás:**
1. Puedes escribir en los inputs (el texto aparece).
2. Si haces clic en "Iniciar Sesión" sin llenar nada, aparece el error rojo.
3. Si escribes `admin@test.com` / `123456`, aparece una alerta de éxito.
4. Si escribes otras credenciales, aparece el error "Credenciales incorrectas".

**<div align="right"><a href="#4-estado-con-usestate">Volver</a></div>**

---

## 4.9. ✅ Verificación

#### 4.9.1. Iniciar el servidor

```bash
npm run dev
```

#### 4.9.2. Resultado esperado en el navegador

✅ El formulario de login se ve igual que antes
<br>✅ Puedes escribir en los campos de email y contraseña
<br>✅ Al enviar sin datos, aparece el `AlertMessage` rojo
<br>✅ Con `admin@test.com` / `123456` sale una alerta de éxito
<br>✅ La consola del navegador (F12) **no muestra errores**

#### 4.9.3. Checklist de comprensión

✅ Sé qué es el estado y en qué se diferencia de las props
<br>✅ Sé usar `useState` con un valor inicial
<br>✅ Sé que la función `set` es asíncrona
<br>✅ Sé crear objetos nuevos con spread (`...prev`) para actualizar estado
<br>✅ Sé usar la función de actualización (`prev => ...`) cuando dependo del estado anterior
<br>✅ Sé las reglas de los hooks (solo nivel superior y en componentes funcionales)
<br>✅ Entiendo cómo el `LoginView` reacciona cuando el usuario escribe

**<div align="right"><a href="#4-estado-con-usestate">Volver</a></div>**

---

## 4.10. 🚨 Solución de problemas comunes

#### 4.10.1. Error: `Cannot read properties of undefined (reading 'email')`

**Problema:** Estás accediendo a `credentials.email` sin haber inicializado `credentials`.

**Solución:** Asegúrate de que `useState` tenga un objeto inicial:

```jsx
const [credentials, setCredentials] = useState({ email: '', password: '' })
```

#### 4.10.2. El input no se actualiza al escribir

**Problema:** Olvidaste el `onChange` o el `value`.

**Solución:** Asegúrate de tener ambos:

```jsx
<input value={credentials.email} onChange={handleChange} />
```

#### 4.10.3. Error: `Too many re-renders`

**Problema:** Llamaste a `setEstado` directamente en el cuerpo del componente (sin un evento).

```jsx
// ❌ Mal: provoca un bucle infinito
setContador(contador + 1)
```

**Solución:** Llama a `set` dentro de un evento (`onClick`, `onSubmit`, etc.) o dentro de un `useEffect` (Paso 5).

#### 4.10.4. El estado no se actualiza (muestra el valor anterior)

**Problema:** Intentaste leer el estado justo después de llamar a `set`.

**Solución:** Recuerda que `set` es asíncrono. Si necesitas el nuevo valor, usa la función de actualización:

```jsx
setContador(prev => prev + 1)
```

#### 4.10.5. Pantalla en blanco: `useState is not defined`

**Problema:** Olvidaste importar `useState` en `LoginView.jsx`.

**Solución:** Agrega al inicio del archivo:

```jsx
import { useState } from 'react'
```

**<div align="right"><a href="#4-estado-con-usestate">Volver</a></div>**

---

## 4.11. 📚 Recursos adicionales

- [React — Añadir interactividad con estado](https://es.react.dev/learn/adding-interactivity)
- [React — `useState` (API reference)](https://es.react.dev/reference/react/useState)
- [React — Reglas de los hooks](https://es.react.dev/reference/rules/rules-of-hooks)
- [MDN — Spread operator](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Spread_syntax)

---

<div align="center">
  <table border="0">
    <tr>      
      <td align="center">3. <a href="step203.md">Componentes funcionales y props</a></td>
      <td align="center"><a href="step000.md">Curso React</a></td>
      <td align="center">5. <a href="step205.md">Efectos secundarios con useEffect</a></td>
    </tr>
  </table>
</div>

---