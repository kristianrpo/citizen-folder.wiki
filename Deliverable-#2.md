# 1. Especificación de Casos de Uso

## 1.1. UC-01 — Registro de ciudadano en Carpeta Ciudadana

### 1.1.1. Diagrama de Caso de Uso

<img width="910" height="113" alt="image" src="https://github.com/user-attachments/assets/6efd09e0-d35e-4808-ad51-9e128294b2ec" />

---

### 1.1.2. Especificación del Caso de Uso

| **Campo** | **Descripción** |
|------------|----------------|
| **Nombre** | Registro de ciudadano en Carpeta Ciudadana |
| **Identificador** | UC-01 |
| **Actores** | **Principal:** Ciudadano (Usuario) <br> **Secundario/externo:** Central Registry MinTIC (verificación y unicidad global) |
| **Propósito / Objetivo** | Crear la cuenta del ciudadano en el Operador garantizando la unicidad nacional mediante consulta/registro en el Central Registry. |
| **Disparador** | El ciudadano hace clic en “Registrarme” desde la landing o el navbar (CTA). |

---

### 1.1.3. Precondiciones
1. El ciudadano **no debe estar registrado** en ningún operador (validación con Central Registry).  
2. El portal del Operador está disponible junto con los servicios de autenticación.

### 1.1.4. Postcondiciones
- **Éxito:**
  - Cuenta creada en el Operador.  
  - Identificación del ciudadano registrada en el Central Registry (evita duplicados).  
  - Redirección a la página de **Login**.  
- **Fracaso:**
  - No se crea la cuenta; se informa el motivo y se registra auditoría (caída de servicios o fallas de validación).

---

### 1.1.5. Flujo Principal (Éxito)
1. El ciudadano ingresa a la **landing** del Operador.  
2. Hace clic en **“Registrarme”** (CTA/navbar).  
3. El sistema muestra el **formulario** (datos obligatorios).  
4. El ciudadano diligencia los campos y **acepta** el registro.  
5. El sistema valida **formatos/completitud** (contraseña, correo).  
6. El sistema consulta al **Central Registry** para verificar **unicidad** por identificación.  
7. Si la identidad es **única**, el sistema **crea la cuenta** en el Operador y **registra** al ciudadano en el Central Registry.  
8. El sistema muestra **“Cuenta creada exitosamente”** y **redirige a Login**.  

---

### 1.1.6. Flujos Alternos / Excepciones
- **A1 — Usuario ya registrado en otro operador:**  
  Central Registry indica que la identificación ya existe → Denegar creación local y mostrar mensaje.

- **A2 — Contraseña menor a 8 caracteres:**  
  La contraseña no cumple la política → mostrar validación en línea y no continuar hasta corregir.

- **A3 — Central Registry caído / no disponible:**  
  Timeout o error al consultar → reintento breve; si persiste, interrumpir registro y mostrar mensaje.

---

### 1.1.7. Reglas de Negocio
- **RN-01:** Unicidad nacional por identificación administrada por el Central Registry.  
- **RN-02:** Contraseña ≥ 8 caracteres (puede incluir requisitos de complejidad).  
- **RN-03:** Aceptación obligatoria de Términos y Política de Datos.

---

### 1.1.8. Requisitos No Funcionales (RNF)
- **Seguridad:** Contraseñas con hashing seguro.  
- **Disponibilidad:** Manejo de degradación si Central Registry está caído.  
- **Usabilidad:** Validaciones en línea y mensajes claros para errores típicos.  

---

### 1.1.9. Datos / Campos
- **Entrada:** tipo/número de identificación, nombres, correo electrónico, contraseña, aceptación de términos.  
- **Integraciones:**  
  - *Central Registry:* consulta de unicidad y marcación de registro.  
- **Salida:** confirmación de alta y redirección a **Login**.

## 1.2. UC-02 — Autenticación de usuario en la plataforma

### 1.2.1. Diagrama de Caso de Uso

<img width="455" height="111" alt="image" src="https://github.com/user-attachments/assets/7285c4f0-923d-4672-85b5-977a8ac50ebb" />


---

### 1.2.2. Especificación del Caso de Uso

| **Campo** | **Descripción** |
|---|---|
| **Nombre** | Autenticación de usuario (Login) |
| **Identificador** | UC-02 |
| **Actores** | **Principal:** Ciudadano (Usuario) |
| **Propósito / Objetivo** | Permitir que el ciudadano inicie sesión para acceder a su perfil y funcionalidades (gestión de documentos, etc.). |
| **Disparador** | El ciudadano hace clic en **“Iniciar sesión / Login”** en el portal, ingresa sus credenciales y confirma. |

---

### 1.2.3. Precondiciones
1. El ciudadano **ya está registrado** y su cuenta se encuentra **activa**.  
2. La plataforma y el servicio de autenticación está disponible.

### 1.2.4. Postcondiciones
- **Éxito:**
  - El sistema **valida credenciales** y emite **JWT** (y refresh token).  
  - Se crea **sesión** de usuario y se habilita el acceso al perfil/funcionalidades.
- **Fracaso:**
  - No se inicia sesión; se informa el motivo (credenciales inválidas, cuenta bloqueada, etc.) y se registra auditoría.

---

### 1.2.5. Flujo Principal (Éxito)
1) El ciudadano navega al **portal** y selecciona **“Iniciar sesión”**.  
2) El sistema presenta el **formulario** de login.  
3) El ciudadano **ingresa correo y contraseña** y confirma.  
4) El sistema **valida** formato mínimo y existencia del usuario.  
5) El sistema **verifica la contraseña** contra el almacenamiento seguro (hash).  
6) Si es correcto, el sistema **emite un JWT** (y refresh token) y **crea la sesión**.  
7) El sistema **redirige** a la página principal con acceso a funcionalidades.

---

### 1.2.6. Flujos Alternos / Excepciones
- **A1 — Credenciales inválidas:**  
  Tras verificar, el sistema rechaza el login y muestra **“usuario y/o contraseña incorrectos”**. **Incrementa contador** de intentos fallidos.

- **A2 — Cuenta bloqueada / demasiados intentos:**  
  Si se superan *N* intentos (p. ej., 5), **bloquear temporalmente** la cuenta y mostrar mensaje con próximos pasos (espera X min, recuperar contraseña).

- **A3 — Servicio no disponible:**  
  Si el servicio de autenticación/JWT falla, informar indisponibilidad

---

### 1.2.7. Reglas de Negocio
- **RN-01:** Las contraseñas se almacenan con **hashing seguro**.  
- **RN-02:** **Bloqueo temporal** tras *N* intentos fallidos (configurable).  
- **RN-03:** **JWT** con **expiración** definida y **rol** asociado.  
- **RN-04:** Política de sesión (inactividad máxima; renovación vía refresh token).

---

### 1.2.8. Requisitos No Funcionales (RNF)
- **Disponibilidad:** Manejo de degradación ante caídas del servicio de autenticación.  
- **Usabilidad:** Mensajes claros; opción “Olvidé mi contraseña”.

---

### 1.2.9. Datos / Campos
- **Entrada:** correo electrónico, contraseña.  
- **Procesamiento:** validación de usuario, verificación de contraseña (hash), emisión de JWT (claims mínimos).  
- **Salida:** confirmación de inicio de sesión, **JWT** (y refresh token), **redirección a página principal*.
