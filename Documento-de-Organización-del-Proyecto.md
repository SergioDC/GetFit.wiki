## 1. Work Breakdown Structure (WBS)

La **Estructura de Desglose de Trabajo (WBS)** detalla todas las tareas y sub-tareas necesarias para desarrollar la aplicación. A continuación, se presentan las actividades organizadas por fases:

### 1.1 Fase 0: Preparación y Configuración

1. **Análisis del SRS**  
   - Revisar y comprender todos los requisitos funcionales y no funcionales.  
   - Alinear la visión técnica y de producto.

2. **Configuración del Entorno**  
   - Instalar y/o actualizar Flutter SDK.  
   - Verificar compatibilidad de versión para Flutter Web.  
   - Configurar IDE (VSCode, Android Studio o similar).

3. **Configuración de Herramientas**  
   - Crear repositorio (GitHub/GitLab/Bitbucket).  
   - Establecer lineamientos de commits y ramas.  
   - Integrar herramientas para CI/CD (opcional).

### 1.2 Fase 1: Autenticación y Gestión de Usuarios

1. **Integración con Google Sign-In**  
   - Configurar proyecto en Google Cloud Console.  
   - Implementar flujo OAuth para Flutter Web.  
   - Verificar correcto almacenamiento del ID de usuario en Firebase.

2. **Manejo de Sesión**  
   - Configurar el uso de tokens o credenciales de Firebase para mantener sesiones.  
   - Implementar funcionalidad de Logout.

3. **Internacionalización Inicial**  
   - Añadir soporte para inglés y español en los textos de autenticación.  
   - Configurar archivos de localización (ej. `intl` en Flutter).

### 1.3 Fase 2: Gestión de Grupos

1. **Creación y Estructura de Grupos**  
   - Definir modelo de datos en Firebase (colecciones, documentos, campos).  
   - Implementar lógica para creación de grupos (nombre, contraseña).

2. **Unirse a Grupos Existentes**  
   - Flujos para buscar grupo por nombre.  
   - Validación de la contraseña de grupo.  
   - Control de errores (grupo no encontrado, contraseña incorrecta).

3. **Pantalla de Selección de Grupo**  
   - Visualización de grupos a los que el usuario pertenece.  
   - Integrar cambios de idioma en textos y labels.

### 1.4 Fase 3: Registro de Pesos

1. **Modelo de Datos para Registros**  
   - Estructura en Firebase (colecciones para pesos, referencias a usuarios y grupos).  
2. **Añadir Pesadas**  
   - Formulario para el ingreso del peso y la fecha.  
   - Validaciones (peso válido, fecha no futura, etc.).  
3. **Persistencia**  
   - Guardar registro en la base de datos asociado a la cuenta del usuario y su grupo.

### 1.5 Fase 4: Visualización y Gamificación

1. **Vista Global de Grupo**  
   - “Carrera” o ranking que muestre quién va perdiendo más peso o quién está más cerca de su objetivo.  
   - Diseño gráfico básico o diagramación de la carrera.

2. **Gráficas Históricas**  
   - Gráfica lineal para cada usuario con sus diferentes pesadas.  
   - Gráfica comparativa opcional si se requiere.

3. **Animaciones y Feedback**  
   - Animaciones ligeras en actualizaciones de datos (ej. transiciones en la carrera).  
   - Indicadores de carga (loading spinners o progress bars).

### 1.6 Fase 5: Internacionalización Completa

1. **Configuración de Localización**  
   - Preparar archivos `.arb` o `.json` (según la estrategia) para textos en inglés y español.  
   - Ajustar componentes para que cambien de idioma dinámicamente.

2. **Validación de Lenguaje**  
   - Revisar pantallas y flujos para asegurar la traducción completa.  
   - Asegurar la persistencia de la preferencia de idioma, si es requerido.

### 1.7 Fase 6: Despliegue y Configuración de Hosting

1. **Despliegue en Firebase / Azure**  
   - Configurar `firebase.json` (si se usa Hosting de Firebase) o los parámetros de Azure Web App.  
   - Integrar CI/CD (opcional).

2. **Configuración de Dominios**  
   - Enlazar dominio personalizado (opcional).  
   - Pruebas de acceso y configuración de SSL/TLS (si aplica).

### 1.8 Fase 7: Pruebas e Iteraciones Finales

1. **Pruebas Unitarias e Integración**  
   - Implementar los casos de prueba descritos en el Plan de Pruebas.  
2. **Correcciones y Ajustes**  
   - Revisar resultados de pruebas, corregir bugs o inconsistencias.  
3. **Documentación Final**  
   - Actualizar documentación técnica (README, guías de instalación y uso).  
   - Preparar notas de lanzamiento (si se requiere).

---

## 2. Plan de Implementación

El **Plan de Implementación** describe en detalle cómo se desarrollará la solución, incluyendo la estructura de proyectos, patrones y componentes principales.

### 2.1 Estructura del Proyecto en Flutter

Se recomienda organizar el proyecto en directorios básicos:


root  
┣ lib  
│   ┣ models/             (Clases de datos: User, Group, WeightRecord)  
│   ┣ services/           (Servicios de Firebase, autenticación, etc.)  
│   ┣ screens/            (Pantallas principales y subpantallas)  
│   ┣ widgets/            (Widgets comunes, reusables)  
│   ┣ l10n/               (Archivos de localización para i18n)  
│   ┗ main.dart           (Punto de entrada de la app)  
┣ test/                   (Pruebas unitarias e integración)  
┣ web/                    (Ajustes específicos para Flutter Web)  
┗ pubspec.yaml            (Dependencias y configuración) 

**Objetivos clave:**
- Separar la lógica de negocio (servicios, modelos) de la capa de presentación (pantallas, widgets).  
- Facilitar el mantenimiento y escalabilidad mínima necesaria.

### 2.2 Patrones de Arquitectura

1. **Gestión de Estado**  
   - Se recomienda utilizar **Provider**, **Riverpod** o **Bloc** para administrar el estado global (información de usuario, grupo, etc.).  
   - Esto asegura consistencia y facilita las pruebas, especialmente en los flujos complejos (cambio de grupos, actualización de peso).

2. **Comunicación con Firebase**  
   - A través de librerías oficiales de FlutterFire.  
   - Creación de servicios especializados para cada parte (AuthService, GroupService, WeightService).

3. **Internacionalización (i18n)**  
   - Uso del paquete oficial `flutter_localizations` y, si se desea, `intl`.  
   - Mantenimiento de archivos de traducción para inglés y español.

### 2.3 Fases de Implementación Detalladas

1. **Integración de Google Sign-In**  
   - Uso de `firebase_auth` y `google_sign_in`.  
   - Validar flujo en web: algunos pasos difieren en Flutter Web frente a mobile.

2. **Creación de Grupos y Unión a Grupos**  
   - Modelo en Firestore:  
     - Colección `groups` (campos: `name`, `password`, `ownerId`, `members[]`).  
   - Servicios:  
     - `GroupService` con métodos `createGroup(...)`, `joinGroup(...)`, `getGroupsForUser(...)`.

3. **Registro de Peso**  
   - Colección `weights`: cada documento con `userId`, `groupId`, `weight`, `date`.  
   - Pantalla de entrada y validaciones mínimas.

4. **Visualización (Gamificación y Gráficas)**  
   - **Gamificación**: pantalla que recupere los pesos de cada usuario en un grupo para calcular el que más ha bajado, mostrando una “carrera”.  
   - **Gráficas**: se pueden usar librerías como `charts_flutter` o `syncfusion_flutter_charts`.

5. **Internacionalización**  
   - Configurar el mecanismo de localización.  
   - Asegurar que los textos en todas las pantallas estén traducidos (ES/EN).

6. **Despliegue**  
   - `flutter build web` para generar la carpeta `build/web`.  
   - Publicar en Azure (o Firebase Hosting) siguiendo la guía oficial de cada plataforma.

### 2.4 Herramientas de Apoyo

- **Git** para control de versiones.  
- **GitHub Actions** / **Azure Pipelines** para CI/CD (opcional).  
- **Firebase Console** para monitorizar la base de datos y la autenticación.

---

## 3. Plan de Pruebas

El **Plan de Pruebas** describe la estrategia general para asegurar la calidad del software, indicando los tipos de pruebas, responsabilidades y el flujo para la verificación y validación.

### 3.1 Alcance de las Pruebas

Este plan cubre:
- **Pruebas Unitarias**: asegurarse de que cada módulo y componente funcione de forma aislada.  
- **Pruebas de Integración**: verificar que los componentes colaboren correctamente (por ejemplo, la grabación de peso con la base de datos).  
- **Pruebas Funcionales** (manuales o automatizadas): validar que las funcionalidades básicas (registro, login, unión a grupos, etc.) cumplan las expectativas.  
- **Pruebas de Internacionalización**: confirmar que el cambio de idioma se realiza correctamente en todas las vistas.

### 3.2 Tipos de Pruebas

1. **Pruebas Unitarias**  
   - Se centrarán en los **modelos** (`User`, `Group`, etc.) y **servicios** (`AuthService`, `GroupService`, etc.).  
   - Framework sugerido: `flutter_test` y/o librerías como `mockito` para simulación de dependencias.

2. **Pruebas de Integración**  
   - Asegurar que la aplicación se comunique bien con Firebase.  
   - Verificar flujos más amplios: creación de usuario + creación de grupo + añadir peso.

3. **Pruebas de UI**  
   - Opcionalmente, se pueden implementar con `integration_test` o librerías como `Flutter Driver` para simular clics, inputs, etc.

4. **Pruebas de Internacionalización**  
   - Revisar que los textos cambian correctamente de español a inglés y viceversa.  
   - Confirmar que no existan “cadenas hardcodeadas” que no se traduzcan.

### 3.3 Estrategia de Ejecución

1. **Entorno de Pruebas**  
   - Se usará la misma configuración de Firebase pero con colecciones “sandbox” o una instancia separada (si se desea un entorno de staging).

2. **Frecuencia de Ejecución**  
   - Se recomienda ejecutar pruebas unitarias e integraciones de forma automática en cada push (si se configura CI).  
   - Al menos una verificación manual por desarrollador antes de integrar cambios en la rama principal.

3. **Criterios de Aceptación**  
   - Todas las pruebas unitarias deben pasar con 100% de éxito.  
   - Las pruebas de integración clave (autenticación, registro de peso, cambio de idioma) deben ejecutarse sin errores.  
   - No debe haber bloqueadores críticos antes de un despliegue en producción.

### 3.4 Responsabilidades

- **Equipo de Desarrollo**: creará y mantendrá las pruebas unitarias e integración.  
- **QA / Tester (si lo hay)**: validará manualmente la UI, la internacionalización y la usabilidad.  
- **Líder Técnico / Arquitecto**: supervisará que se cumplan buenas prácticas y revisará la cobertura de pruebas.

---

## 4. Conclusión

Este documento combina:

1. **El WBS**, que ofrece una visión organizada de todas las tareas del proyecto en fases y subfases.  
2. **El Plan de Implementación**, que detalla la estructura de la aplicación, patrones de arquitectura y los pasos para crear cada funcionalidad en Flutter Web.  
3. **El Plan de Pruebas**, que especifica qué tipos de pruebas se realizarán, su alcance y los criterios de aceptación.

La aplicación final debe cumplir los requisitos establecidos en el SRS y asegurar una experiencia fluida y confiable para los usuarios. Cualquier cambio en estos planes deberá revisarse y documentarse para mantener la coherencia del desarrollo.