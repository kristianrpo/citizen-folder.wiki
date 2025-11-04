# 1. Casos de Uso

## 1.1. Diagrama UML
## 1.2. Especificación de Casos de Uso

### 1.2.1. UC-01 — Registro de ciudadano en Carpeta Ciudadana

#### 1.2.1.1. Especificación del Caso de Uso

| **Campo** | **Descripción** |
|------------|----------------|
| **Nombre** | Registro de ciudadano en Carpeta Ciudadana |
| **Identificador** | UC-01 |
| **Actores** | **Principal:** Ciudadano (Usuario) <br> **Secundario/externo:** Central Registry MinTIC (verificación y unicidad global) |
| **Propósito / Objetivo** | Crear la cuenta del ciudadano en el Operador garantizando la unicidad nacional mediante consulta/registro en el Central Registry. |
| **Disparador** | El ciudadano hace clic en “Registrarme” desde la landing o el navbar (CTA). |

---

#### 1.2.1.2. Precondiciones
1. El ciudadano **no debe estar registrado** en ningún operador (validación con Central Registry).  
2. El portal del Operador está disponible junto con los servicios de autenticación.

#### 1.2.1.3. Postcondiciones
- **Éxito:**
  - Cuenta creada en el Operador.  
  - Identificación del ciudadano registrada en el Central Registry (evita duplicados).  
  - Redirección a la página de **Login**.  
- **Fracaso:**
  - No se crea la cuenta; se informa el motivo y se registra auditoría (caída de servicios o fallas de validación).

---

#### 1.2.1.4. Flujo Principal (Éxito)
1. El ciudadano ingresa a la **landing** del Operador.  
2. Hace clic en **“Registrarme”** (CTA/navbar).  
3. El sistema muestra el **formulario** (datos obligatorios).  
4. El ciudadano diligencia los campos y **acepta** el registro.  
5. El sistema valida **formatos/completitud** (contraseña, correo).  
6. El sistema consulta al **Central Registry** para verificar **unicidad** por identificación.  
7. Si la identidad es **única**, el sistema **crea la cuenta** en el Operador y **registra** al ciudadano en el Central Registry.  
8. El sistema muestra **“Cuenta creada exitosamente”** y **redirige a Login**.  

---

#### 1.2.1.5. Flujos Alternos / Excepciones
- **A1 — Usuario ya registrado en otro operador:**  
  Central Registry indica que la identificación ya existe → Denegar creación local y mostrar mensaje.

- **A2 — Contraseña menor a 8 caracteres:**  
  La contraseña no cumple la política → mostrar validación en línea y no continuar hasta corregir.

- **A3 — Central Registry caído / no disponible:**  
  Timeout o error al consultar → reintento breve; si persiste, interrumpir registro y mostrar mensaje.

---

#### 1.2.1.6. Reglas de Negocio
- **RN-01:** Unicidad nacional por identificación administrada por el Central Registry.  
- **RN-02:** Contraseña ≥ 8 caracteres (puede incluir requisitos de complejidad).  
- **RN-03:** Aceptación obligatoria de Términos y Política de Datos.

---

#### 1.2.1.7. Requisitos No Funcionales (RNF)
- **Seguridad:** Contraseñas con hashing seguro.  
- **Disponibilidad:** Manejo de degradación si Central Registry está caído.  
- **Usabilidad:** Validaciones en línea y mensajes claros para errores típicos.  

---

#### 1.2.1.8. Datos / Campos
- **Entrada:** tipo/número de identificación, nombres, correo electrónico, contraseña, aceptación de términos.  
- **Integraciones:**  
  - *Central Registry:* consulta de unicidad y marcación de registro.  
- **Salida:** confirmación de alta y redirección a **Login**.

### 1.2.2. UC-02 — Autenticación de usuario en la plataforma

#### 1.2.2.1. Especificación del Caso de Uso

| **Campo** | **Descripción** |
|---|---|
| **Nombre** | Autenticación de usuario (Login) |
| **Identificador** | UC-02 |
| **Actores** | **Principal:** Ciudadano (Usuario) |
| **Propósito / Objetivo** | Permitir que el ciudadano inicie sesión para acceder a su perfil y funcionalidades (gestión de documentos, etc.). |
| **Disparador** | El ciudadano hace clic en **“Iniciar sesión / Login”** en el portal, ingresa sus credenciales y confirma. |

---

#### 1.2.2.2. Precondiciones
1. El ciudadano **ya está registrado** y su cuenta se encuentra **activa**.  
2. La plataforma y el servicio de autenticación está disponible.

#### 1.2.2.3. Postcondiciones
- **Éxito:**
  - El sistema **valida credenciales** y emite **JWT** (y refresh token).  
  - Se crea **sesión** de usuario y se habilita el acceso al perfil/funcionalidades.
- **Fracaso:**
  - No se inicia sesión; se informa el motivo (credenciales inválidas, cuenta bloqueada, etc.) y se registra auditoría.

---

#### 1.2.2.4. Flujo Principal (Éxito)
1) El ciudadano navega al **portal** y selecciona **“Iniciar sesión”**.  
2) El sistema presenta el **formulario** de login.  
3) El ciudadano **ingresa correo y contraseña** y confirma.  
4) El sistema **valida** formato mínimo y existencia del usuario.  
5) El sistema **verifica la contraseña** contra el almacenamiento seguro (hash).  
6) Si es correcto, el sistema **emite un JWT** (y refresh token) y **crea la sesión**.  
7) El sistema **redirige** a la página principal con acceso a funcionalidades.

---

#### 1.2.2.5. Flujos Alternos / Excepciones
- **A1 — Credenciales inválidas:**  
  Tras verificar, el sistema rechaza el login y muestra **“usuario y/o contraseña incorrectos”**. **Incrementa contador** de intentos fallidos.

- **A2 — Cuenta bloqueada / demasiados intentos:**  
  Si se superan *N* intentos (p. ej., 5), **bloquear temporalmente** la cuenta y mostrar mensaje con próximos pasos (espera X min, recuperar contraseña).

- **A3 — Servicio no disponible:**  
  Si el servicio de autenticación/JWT falla, informar indisponibilidad

---

#### 1.2.2.6. Reglas de Negocio
- **RN-01:** Las contraseñas se almacenan con **hashing seguro**.  
- **RN-02:** **Bloqueo temporal** tras *N* intentos fallidos (configurable).  
- **RN-03:** **JWT** con **expiración** definida y **rol** asociado.  
- **RN-04:** Política de sesión (inactividad máxima; renovación vía refresh token).

---

#### 1.2.2.7. Requisitos No Funcionales (RNF)
- **Disponibilidad:** Manejo de degradación ante caídas del servicio de autenticación.  
- **Usabilidad:** Mensajes claros; opción “Olvidé mi contraseña”.

---

#### 1.2.2.8. Datos / Campos
- **Entrada:** correo electrónico, contraseña.  
- **Procesamiento:** validación de usuario, verificación de contraseña (hash), emisión de JWT (claims mínimos).  
- **Salida:** confirmación de inicio de sesión, **JWT** (y refresh token), **redirección a página principal*.



### 1.2.3. UC-03 — Cargar documentos

#### 1.2.3.1. Especificación del Caso de Uso

| **Campo** | **Descripción** |
|---|---|
| **Nombre** | Cargar documentos |
| **Identificador** | UC-03 |
| **Actores** | **Principal:** Ciudadano (Usuario) |
| **Propósito / Objetivo** | Permitir al ciudadano subir un documento a su Carpeta, almacenando el binario y metadatos (incluido hash de integridad), con validación de tamaño y tipo. |
| **Disparador** | El ciudadano, desde el panel de documentos, selecciona **“Subir documento”**. |

---

#### 1.2.3.2. Precondiciones
1. El ciudadano **está autenticado** (UC-02).  
2. La plataforma y el almacenamiento de documentos están disponibles.

#### 1.2.3.3. Postcondiciones
- **Éxito:**
  - El documento queda almacenado (binario) y se registran **metadatos**: título/nombre, tamaño, tipo MIME, **hash** (p. ej., SHA-256), fecha/hora, estado.
  - El documento aparece en la **lista de documentos** del ciudadano.
- **Fracaso:**
  - No se almacena el documento; se informa la causa (tipo/tamaño no permitido, error de red/servidor) y se registra auditoría.

---

#### 1.2.3.4. Flujo Principal (Éxito)
1) El ciudadano abre el **panel de documentos** y pulsa **“Subir documento”**.  
2) El sistema muestra el **selector** para elegir archivo.  
3) El ciudadano selecciona un archivo válido (p. ej., `application/pdf`) y confirma.  
4) El sistema **valida tipo y tamaño** (≤ **límite de MB** configurado).  
5) El sistema procesa la **carga preliminar** del archivo.  
6) El sistema calcula el **hash** del documento y prepara **metadatos**.  
7) El ciudadano **confirma la subida** definitiva.  
8) El sistema **almacena** el binario y persiste los **metadatos** (incluido hash).  
9) El sistema muestra **“Documento cargado exitosamente”** y actualiza la **lista** con el nuevo documento.

---

#### 1.2.3.5. Flujos Alternos / Excepciones
- **A1 — Tipo de archivo no permitido:**  
  En el paso 4, si el tipo no está en la lista (p. ej., solo `application/pdf`), **rechazar** y mostrar política de formatos.

- **A2 — Tamaño excede el máximo:**  
  En el paso 4, si el tamaño supera el **límite de MB**, **rechazar** y mostrar el máximo permitido.

- **A3 — Usuario cancela carga preliminar:**  
  En el paso 5, si el usuario cancela, **descartar** y volver a la lista sin cambios permanentes.

---

#### 1.2.3.6. Reglas de Negocio
- **RN-01:** **Tipos permitidos**: al menos `application/pdf` (ampliable por política).  
- **RN-02:** **Tamaño máximo** de archivo en **MB** (configurable).  
- **RN-03:** Cálculo y almacenamiento de **hash** (p. ej., **SHA-256**) para integridad.  
- **RN-04:** El documento queda asociado **únicamente** al ciudadano autenticado.

---

#### 1.2.3.7. Requisitos No Funcionales (RNF)
- **Seguridad:** Carga bajo **TLS**; control de acceso por usuario; hash seguro; sanitización del nombre de archivo.  
- **Rendimiento:** Validación/confirmación con latencia aceptable; manejo de archivos grandes con feedback de progreso.  
- **Disponibilidad:** Reintentos y mensajes claros ante fallas transitorias.  
- **Usabilidad:** Estados de **pre-carga**, **confirmar** y **eliminar** visibles y accesibles.

---

#### 1.2.3.8. Datos / Campos
- **Entrada:** archivo (binario).  
- **Metadatos:** nombre de archivo, tamaño, **tipo MIME**, **hash (SHA-256)**, fecha/hora, estado (preliminar, cargado).  
- **Salida:** confirmación de carga, documento en la **lista** del ciudadano.


### 1.2.4. UC-04 — Eliminar documentos

#### 1.2.4.1. Especificación del Caso de Uso

| **Campo** | **Descripción** |
|---|---|
| **Nombre** | Eliminar documentos |
| **Identificador** | UC-04 |
| **Actores** | **Principal:** Ciudadano (Usuario) |
| **Propósito / Objetivo** | Permitir al ciudadano eliminar uno o varios documentos de su Carpeta y reflejar la eliminación en la lista de documentos. |
| **Disparador** | El ciudadano, desde el panel/lista de documentos, elige **Eliminar** sobre un documento o selecciona **Varios** y usa **“Eliminar seleccionados”**. |

---

#### 1.2.4.2. Precondiciones
1. El ciudadano **está autenticado** (UC-02).  
2. Existen **documentos** en la carpeta del ciudadano.

#### 1.2.4.3. Postcondiciones
- **Éxito:**
  - El/los documento(s) seleccionado(s) quedan **eliminados** (binario y metadatos) y **ya no aparecen** en la lista.
- **Fracaso:**
  - No se elimina nada; se informa el motivo (cancelación del usuario, error de servidor, documento inexistente) y se registra auditoría.

---

#### 1.2.4.4. Flujo Principal (Éxito)
**A) Eliminación individual**  
1) El ciudadano pulsa **Eliminar** en un documento de la lista.  
2) El sistema muestra un **diálogo de confirmación** (nombre del documento).  
3) El ciudadano **confirma** la eliminación.  
4) El sistema **elimina** el binario y sus **metadatos** asociados.  
5) El sistema **actualiza** la lista y muestra **“Documento eliminado”**.

**B) Eliminación múltiple**  
1) El ciudadano pulsa eliminar todos los documentos.  
2) El sistema muestra un **diálogo de confirmación** (cantidad a eliminar).  
3) El ciudadano **confirma**.  
4) El sistema elimina **todos** los documentos seleccionados (binario + metadatos).  
5) El sistema **actualiza** la lista y muestra **“Documentos eliminados”**.

---

#### 1.2.4.5. Flujos Alternos / Excepciones
- **A1 — Cancelación por el usuario:**  
  En los pasos de confirmación, si el usuario **cancela**, no se elimina nada y se mantiene la lista.
- **A2 — Documento inexistente o ya eliminado:**  
  Si al procesar no se encuentra el documento, **omitir** ese item, registrar incidencia y continuar (en múltiple) o informar (en individual).
- **A3 — Error de servidor/almacenamiento:**  
  Si falla la eliminación (binario o metadatos), **detener** la operación correspondiente, informar al usuario y registrar evento (permitir reintento).
- **A4 — Falta de permisos (propiedad):**  
  Si el documento no pertenece al ciudadano, **denegar** y registrar auditoría.

---

#### 1.2.4.6. Reglas de Negocio
- **RN-01:** Solo se pueden eliminar **documentos del ciudadano autenticado**.  
- **RN-02:** La eliminación aplica a **binario** y **metadatos** (título, tipo, hash, etc.).  
- **RN-03:** Confirmación explícita antes de eliminar (individual o múltiple).  
- **RN-04 (opcional):** Política de **soft delete** vs **hard delete** (si aplica normativa, conservar en papelera X días).

---

#### 1.2.4.7. Requisitos No Funcionales (RNF)
- **Seguridad:** Verificación de **propiedad** y control de acceso; operaciones bajo **TLS**; auditoría de eliminación.  
- **Rendimiento:** Eliminación múltiple con procesamiento eficiente y feedback de progreso (si aplica).  
- **Disponibilidad:** Manejo robusto de errores y mensajes claros; operación idempotente donde sea posible.  
- **Usabilidad:** Diálogo de confirmación claro; estados de cargando/éxito/error visibles.

---

#### 1.2.4.8. Datos / Campos
- **Entrada:** identificadores de documento(s) a eliminar (uno o varios).  
- **Procesamiento:** validación de propiedad, eliminación de **binario** y **metadatos**, auditoría.  
- **Salida:** mensaje de confirmación y **lista de documentos actualizada**.

### 1.2.5. UC-05 — Visualizar documentos

#### 1.2.5.1. Especificación del Caso de Uso

| **Campo** | **Descripción** |
|---|---|
| **Nombre** | Visualizar documentos |
| **Identificador** | UC-05 |
| **Actores** | **Principal:** Ciudadano (Usuario) |
| **Propósito / Objetivo** | Permitir al ciudadano ver la **lista de documentos** que ha cargado, con su **metadata** (nombre, tamaño, tipo, estado de autenticación) y acciones disponibles (eliminar, detallar). |
| **Disparador** | El ciudadano, desde el panel de documentos, navega a **“Mis documentos”** o ingresa al módulo de documentos tras autenticarse. |

---

#### 1.2.5.2. Precondiciones
1. El ciudadano **está autenticado** (UC-02).  
2. Existen **documentos** previamente cargados **o** el sistema debe manejar el caso de lista vacía de forma amigable.

#### 1.2.5.3. Postcondiciones
- **Éxito:**  
  - Se muestra la **lista** de documentos del ciudadano con su **metadata** y acciones disponibles.  
- **Fracaso:**  
  - No se muestra la lista; se informa el motivo (error de servidor/consulta) y se registra auditoría.

---

#### 1.2.5.4. Flujo Principal (Éxito)
1) El ciudadano accede al **panel de documentos**.  
2) El sistema **consulta** los documentos del ciudadano y sus **metadatos**.  
3) El sistema muestra la **lista/tablas** con:  
   - **Nombre** del documento  
   - **Tamaño (MB/KB)**  
   - **Tipo MIME** (p. ej., `application/pdf`)  
   - **Estado**: *Autenticado* / *No autenticado*  
   - **Acciones**: **Eliminar**, **Ver detalle**  
4) El ciudadano visualiza la lista y puede **interactuar** con las acciones disponibles (sin ejecutarlas aún).

---

#### 1.2.5.5. Flujos Alternos / Excepciones
- **A1 — Lista vacía:**  
  No hay documentos → mostrar **mensaje informativo** y **CTA “Subir documento”**.
- **A2 — Paginación:**  
  El ciudadano usa paginación; el sistema actualiza la lista.
- **A3 — Error al consultar documentos:**  
  Falla en la API/BD → mostrar mensaje de error, registro de evento y opción de **reintentar**.
- **A4 — Inconsistencias de propiedad:**  
  Si se detecta un documento que **no pertenece** al ciudadano, no mostrarlo y registrar auditoría.

---

#### 1.2.5.6. Reglas de Negocio
- **RN-01:** Mostrar **solo** documentos del ciudadano autenticado.  
- **RN-02:** Los **estados** de documento (p. ej., *Autenticado* / *No autenticado*) se obtienen desde los metadatos del sistema.  
- **RN-03:** Se debe manejar paginación cuando existan más de *N* registros.  
- **RN-04:** Las acciones **Eliminar** y **Ver detalle** deben estar disponibles solo para documentos propios.

---

#### 1.2.5.7. Requisitos No Funcionales (RNF)
- **Seguridad:** Verificación de propiedad de documentos; sesión activa.  
- **Rendimiento:** La consulta de documentos debe tener latencia < 2s en condiciones normales.  
- **Usabilidad:** Interfaz clara con tabla o tarjetas; mensajes amigables para lista vacía o errores.

---

#### 1.2.5.8. Datos / Campos
- **Entrada:** Ninguna explícita (solo sesión activa del usuario).  
- **Procesamiento:** Consulta de documentos del ciudadano y carga de metadatos asociados.  
- **Salida:** Lista con metadatos de cada documento: nombre, tipo, tamaño, estado, fecha y acciones disponibles.



### 1.2.6. UC-06 — Ver detalle de documento

#### 1.2.6.1. Especificación del Caso de Uso

| **Campo** | **Descripción** |
|---|---|
| **Nombre** | Ver detalle de documento |
| **Identificador** | UC-06 |
| **Actores** | **Principal:** Ciudadano (Usuario)  |
| **Propósito / Objetivo** | Permitir al ciudadano visualizar el **detalle** de un documento propio: metadatos completos y **vista previa** mediante **URL prefirmada temporal**; además, ofrecer acciones como **Eliminar** y **Autenticar documento**. |
| **Disparador** | El ciudadano selecciona un documento desde **“Visualizar documentos (lista)”** o accede al detalle mediante un enlace del sistema. |

---

#### 1.2.6.2. Precondiciones
1. El ciudadano **está autenticado** (UC-02).  
2. El **documento existe** y **pertenece** al ciudadano.  
3. El documento es de un **tipo soportado** para vista previa.

#### 1.2.6.3. Postcondiciones
- **Éxito:**  
  - Se muestran los **metadatos** y la **vista previa** (mediante URL prefirmada con expiración limitada).  
- **Fracaso:**  
  - Se informa el motivo (no existe, sin permisos, error generando URL, etc.) y se registra auditoría.

---

#### 1.2.6.4. Flujo Principal (Éxito)
1) El ciudadano selecciona un **documento** desde la lista.  
2) El sistema **valida propiedad y permisos** sobre el documento.  
3) El sistema **recupera metadatos** (nombre, tipo MIME, tamaño, hash, estado de autenticación, fecha).  
4) El sistema **genera una URL prefirmada temporal** para vista previa (tiempo de expiración configurable).  
5) El sistema muestra el **detalle**: metadatos + **visor/preview** usando la URL prefirmada.  
6) El sistema ofrece **acciones**: **Eliminar** y **Autenticar documento** (esta última dispara UC-07).

---

#### 1.2.6.5. Flujos Alternos / Excepciones
- **A1 — Documento no encontrado o no pertenece:**  
  Denegar acceso, mostrar mensaje y registrar auditoría.  
- **A2 — Tipo no soportado para vista previa:**  
  Mostrar metadatos; no cargar visor embebido.  
- **A3 — Usuario no autenticado (sesión expirada):**  
  Redirigir a **Autenticarse (UC-02)** y, al volver, retomar el detalle.  
- **A4 — Error de servidor/almacenamiento:**  
  Mostrar mensaje, registrar evento y ofrecer reintentar.

---

#### 1.2.6.6. Reglas de Negocio
- **RN-01:** La **URL prefirmada** debe tener **expiración** corta (p. ej., 5–15 min) y ser de **uso único/scope limitado**.  
- **RN-02:** Solo se muestran documentos **propios** del ciudadano autenticado.  
- **RN-03:** El **estado de autenticación** (Autenticado / No autenticado) proviene de los metadatos del documento.  
- **RN-04:** La acción **Autenticar documento** se gestiona a través de **UC-07**, integrando con **Autenticación Entity**.

---

#### 1.2.6.7. Requisitos No Funcionales (RNF)
- **Seguridad:** Control de acceso por propietario; URLs prefirmadas con expiración y permisos mínimos; TLS end-to-end.  
- **Rendimiento:** Generación de URL y carga de metadatos con latencia aceptable (< 1–2 s p95).  
- **Disponibilidad:** Reintentos controlados al generar URL; manejo de cache/buckets multi-región (si aplica).  
- **Usabilidad:** Visor claro con acciones visibles (Eliminar, Autenticar); manejo de tipos no soportados con fallback a descarga.

---

#### 1.2.6.8. Datos / Campos
- **Entrada:** identificador del documento seleccionado.  
- **Procesamiento:** validación de propiedad, consulta de metadatos, generación de URL prefirmada, render del visor.  
- **Salida:** pantalla de detalle con metadatos y vista previa; acciones disponibles (**Eliminar**, **Autenticar**).


### 1.2.7. UC-07 — Autenticar Documento

#### 1.2.7.1. Especificación del Caso de Uso

| **Campo** | **Descripción** |
|---|---|
| **Nombre** | Autenticar Documento |
| **Identificador** | UC-07 |
| **Actores** | **Principal:** Ciudadano (Usuario) <br> **Secundario:** Autenticación Entity (servicio externo) |
| **Propósito / Objetivo** | Permitir al ciudadano **autenticar** un documento, enviándolo a **Autenticación Entity** para su validación. El sistema gestiona los estados del documento: *No autenticado → En autenticación → Autenticado*. |
| **Disparador** | El ciudadano, desde el detalle del documento (UC-06), hace clic en el botón **“Autenticar”**. |

---

#### 1.2.7.2. Precondiciones
1. El ciudadano **está autenticado** (UC-02).  
2. El ciudadano se encuentra en el **detalle del documento (UC-06)**.  
3. El documento está en estado **No autenticado**.  

#### 1.2.7.3. Postcondiciones
- **Éxito:**  
  - El documento cambia su estado a **Autenticado**.  
  - Se actualiza el registro con **hash** verificado y **fecha de autenticación**.  
- **Fracaso:**  
  - El documento permanece en su estado previo y se informa el motivo del fallo (error de red, validación o respuesta del Entity).  

---

#### 1.2.7.4. Flujo Principal (Éxito)
1) El ciudadano pulsa el botón **“Autenticar”** en el detalle del documento.  
2) El sistema **verifica** que el documento no esté ya autenticado.  
3) El sistema cambia su estado temporal a **“Autenticando”** y **envía solicitud** a **Autenticación Entity** con los datos requeridos.
4) **Autenticación Entity** procesa la solicitud y responde con **éxito o fallo**.  
5) Si la autenticación es exitosa, el sistema cambia el estado del documento a **“Autenticado”** y actualiza su metadata.  
6) El sistema **refresca la vista** del detalle del documento mostrando:  
   - Estado: *Autenticado* (color verde)  
   - Botón **“Autenticar”** deshabilitado  

---

#### 1.2.7.5. Flujos Alternos / Excepciones
- **A1 — Documento ya autenticado:**  
  El sistema no permite volver a autenticar; muestra mensaje “Documento ya autenticado”.  
- **A2 — Fallo en el envío al Entity:**  
  Error de red o servicio caído → se reintenta el envío al mismo por un tiempo determinado.  
- **A3 — Respuesta negativa del Entity:**  
  Autenticación rechazada → estado “No autenticado”, se registra evento con motivo.  
- **A4 — Timeout:**  
  Si no se recibe respuesta dentro del tiempo límite, se marca como no exitoso. 
- **A5 — Usuario no autenticado:**  
  Si la sesión expira, redirigir a **UC-02** antes de reintentar.  

---

#### 1.2.7.6. Reglas de Negocio
- **RN-01:** Un documento autenticado **no puede volver a autenticarse**.  
- **RN-02:** El estado *En autenticación* debe reflejarse visualmente y bloquear acciones simultáneas.  

---

#### 1.2.7.7. Requisitos No Funcionales (RNF)
- **Disponibilidad:** Mecanismo de reintento ante fallos temporales del servicio de autenticación.  
- **Rendimiento:** El tiempo total del proceso debe ser < 10 s promedio.  
- **Usabilidad:** Feedback visual claro de estados; botón deshabilitado tras autenticación exitosa.  

---

#### 1.2.7.8. Datos / Campos
- **Entrada:** Identificador del documento, hash, metadatos.  
- **Procesamiento:** Validación de estado, envío a Autenticación Entity, manejo de respuesta.  
- **Salida:** Documento actualizado (estado y metadata) y actualización visual del detalle.  

