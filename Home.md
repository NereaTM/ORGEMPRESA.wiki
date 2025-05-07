## Departamentos

### 1. **GET /departamentos**
   - **Descripción**: Obtener todos los departamentos.
   - **Método HTTP**: `GET`
   - **Respuesta**: Lista de departamentos, cada uno con los siguientes atributos:
     - `id_departamento`: Identificador único del departamento.
     - `nombre`: Nombre del departamento.
     - `descripcion`: Descripción del departamento (opcional).
     - `imagen`: URL de la imagen del departamento (opcional).
   - **Ejemplo**:
     ```json
     [
       {
         "id_departamento": 1,
         "nombre": "Ventas",
         "descripcion": "Departamento encargado de las ventas",
         "imagen": "https://ventas.com/ventas.jpg"
       },
       {
         "id_departamento": 2,
         "nombre": "Marketing",
         "descripcion": "Departamento responsable de las campañas publicitarias"
       }
     ]
     ```

### 2. **POST /departamentos**
   - **Descripción**: Crea un nuevo departamento.
   - **Método HTTP**: `POST`
   - **Solicitud**: Se envía un objeto JSON con los siguientes campos:
     - `nombre`: Nombre del departamento.
     - `descripcion`: Descripción del departamento (opcional).
     - `imagen`: URL de la imagen del departamento (opcional).
   - **Ejemplo**:
     ```json
     {
       "nombre": "Recursos Humanos",
       "descripcion": "Departamento encargado de la gestión de personal"
     }
     ```
   - **Respuesta**: Devuelve el departamento creado con un nuevo `id_departamento`.

### 3. **DELETE /departamentos/:id**
   - **Descripción**: Elimina un departamento pasandole el `id_departamento`.
   - **Método HTTP**: `DELETE`
   - **Parámetros**: 
     - `id_departamento`: Identificador del departamento que quieres eliminar.
   - **Respuesta**: Devuelve un mensaje de exito o fallo.

### 4. **GET /departamentos/:id**
   - **Descripción**: Obtiene los detalles de un departamento.
   - **Método HTTP**: `GET`
   - **Parámetros**: 
     - `id_departamento`: Identificador del departamento que quieres ver.
   - **Respuesta**: Devuelve un departamento:
     - `id_departamento`: Identificador del departamento.
     - `nombre`: Nombre del departamento.
     - `descripcion`: Descripción del departamento (opcional).
     - `imagen`: URL de la imagen del departamento (opcional).

### 5. **PUT /departamentos/:id**
   - **Descripción**: Modifica los datos de un departamento.
   - **Método HTTP**: `PUT`
   - **Solicitud**: Se envía un objeto JSON con los siguientes campos:
     - `nombre`: Nombre del departamento.
     - `descripcion`: Descripción del departamento (opcional).
     - `imagen`: URL de la imagen del departamento (opcional).
   - **Parámetros**: 
     - `id_departamento`: Identificador del departamento.
   - **Respuesta**: Devuelve el departamento actualizado.

---

## Empleados

### 1. **GET /empleados**
   - **Descripción**: Obtiene todos los empleados.
   - **Método HTTP**: `GET`
   - **Respuesta**: Lista de empleados, cada uno con los siguientes atributos:
     - `id_empleado`: Identificador único del empleado.
     - `nombre`: Nombre del empleado.
     - `dni`: DNI del empleado.
     - `id_departamento`: ID del departamento al que pertenece el empleado.
     - `telefono`: Teléfono del empleado (opcional).
     - `email`: Correo electrónico del empleado (opcional).
   - **Ejemplo**:
     ```json
     [
       {
         "id_empleado": 1,
         "nombre": "Juan Perez",
         "dni": "12345678A",
         "id_departamento": 1,
         "telefono": "636855885",
         "email": "juan.perez@gmail.com"
       },
       {
         "id_empleado": 2,
         "nombre": "Ana Lopez",
         "dni": "87654321B",
         "id_departamento": 2,
         "telefono": "645812797",
         "email": "ana.lopez@gmail.com"
       }
     ]
     ```

### 2. **POST /empleados**
   - **Descripción**: Crea un nuevo empleado.
   - **Método HTTP**: `POST`
   - **Cuerpo de la Solicitud**: Se envía un objeto JSON con los siguientes campos:
     - `nombre`: Nombre del empleado.
     - `dni`: DNI del empleado.
     - `id_departamento`: ID del departamento al que pertenece el empleado.
     - `telefono`: Teléfono del empleado (opcional).
     - `email`: Correo electrónico del empleado (opcional).
   - **Ejemplo**:
     ```json
     {
       "nombre": "Carlos Martinez",
       "dni": "11223344C",
       "id_departamento": 1,
       "telefono": "636456521",
       "email": "carlos.martinez@gmail.com"
     }
     ```
   - **Respuesta**: Devuelve el empleado creado con un nuevo `id_empleado`.

### 3. **DELETE /empleados/:id**
   - **Descripción**: Elimina un empleado pasandole el `id_empleado`.
   - **Método HTTP**: `DELETE`
   - **Parámetros**: 
     - `id_empleado`: Identificador del empleado que quieres eliminar.
   - **Respuesta**: Devuelve un mensaje de exito o fallo.

### 4. **GET /empleados/:id**
   - **Descripción**: Obtiene los detalles de un empleado.
   - **Método HTTP**: `GET`
   - **Parámetros**: 
     - `id_empleado`: Identificador del empleado que quieres ver.
   - **Respuesta**: Devuelve un empleado:
     - `id_empleado`: Identificador del empleado.
     - `nombre`: Nombre del empleado.
     - `dni`: DNI del empleado.
     - `id_departamento`:ID del departamento al que pertenece el empleado.
     - `telefono`: Teléfono del empleado (opcional).
     - `email`: Correo electrónico del empleado (opcional).

### 5. **PUT /empleados/:id**
   - **Descripción**: Modifica los datos de un empleado.
   - **Método HTTP**: `PUT`
   - **Solicitud:** Se envía un objeto JSON con los siguientes campos:
     - `nombre`: Nombre del empleado.
     - `dni`: DNI del empleado.
     - `id_departamento`: ID del departamento al que pertenece el empleado.
     - `telefono`: Teléfono del empleado (opcional).
     - `email`: Correo electrónico del empleado (opcional).
   - **Parámetros**: 
     - `id_empleado`: Identificador del empleado.
   - **Respuesta**: Devuelve el empleado actualizado.

---

## Usuarios

### 1. **POST /login**
   - **Descripción**: Realiza el login de un usuario.
   - **Método HTTP**: `POST`
   - **Solicitud**: Se envía un objeto JSON con las siguientes propiedades:
     - `usuario`: Nombre de usuario.
     - `contraseña`: Contraseña del usuario.
   - **Ejemplo**:
     ```json
     {
       "usuario": "admin",
       "contraseña": "a"
     }
     ```
   - **Respuesta**: Si el login es exitoso, devuelve un mensaje de éxito y una redirección al panel de empleados. Si falla, devuelve un mensaje de error.

### 2. **POST /usuarios**
   - **Descripción**: Crea un nuevo usuario.
   - **Método HTTP**: `POST`
   - **Solicitud**: Se envía un objeto JSON con los siguientes campos:
     - `usuario`: Nombre de usuario.
     - `contraseña`: Contraseña del usuario.
   - **Ejemplo**:
     ```json
     {
       "usuario": "admin",
       "contraseña": "a"
     }
     ```
   - **Respuesta**: Devuelve el usuario creado.

---

