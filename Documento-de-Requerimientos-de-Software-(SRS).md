# Documento de Requerimientos de Software (SRS)

## 1. Introducción

### 1.1 Propósito
El propósito de este documento es detallar los requisitos de la aplicación web (desarrollada con Flutter Web) que permite registrar y visualizar la evolución del peso de diferentes usuarios de manera competitiva, gamificando el proceso de pérdida de peso. Este documento servirá como punto de referencia para el equipo de desarrollo y las partes interesadas.

### 1.2 Alcance
- **Aplicación web** accesible desde navegador.  
- **Gestión de usuarios y grupos**: Los usuarios podrán unirse a grupos, introducir su peso y visualizar su progreso en relación con otros miembros.  
- **Gamificación**: La aplicación mostrará la evolución de la pérdida de peso en forma de “carrera”, motivando a los participantes.  
- **Visualización de datos**: Gráficos que permitan observar la evolución de peso de cada usuario a lo largo del tiempo.

### 1.3 Público Objetivo
- Principalmente **personas de mediana edad con sobrepeso** interesadas en monitorear y compartir su progreso de pérdida de peso con otros.  
- El producto está **orientado a un mercado internacional**.

---

## 2. Objetivos y Funcionalidades Principales

### 2.1 Objetivos
1. **Facilitar la competencia saludable** entre usuarios que deseen perder peso.  
2. **Fomentar la motivación** con un enfoque de gamificación y visualización de “quién va ganando”.  
3. **Proveer una experiencia sencilla** de registro y consulta de datos de peso a lo largo del tiempo.

### 2.2 Funcionalidades Clave
1. **Gestión de autenticación**  
   - Inicio de sesión con Google (OAuth).  
   - Creación o unión a un grupo existente mediante nombre y contraseña del grupo.

2. **Registro de peso**  
   - Añadir el peso en fechas determinadas.  
   - Almacenar estos registros de forma persistente (en línea).

3. **Visualización de progreso**  
   - Ver el “estado global” del grupo en una representación tipo “carrera”.  
   - Mostrar gráficas de la evolución de peso de cada usuario.

4. **Gestión de grupos**  
   - Crear nuevos grupos.  
   - Configurar una contraseña para que otros usuarios se unan.

5. **Internacionalización**  
   - Soporte mínimo para **español** e **inglés**.  
   - Capacidad de cambiar el idioma dentro de la app.

---

## 3. Requisitos Funcionales

### RF1. Autenticación de Usuarios
- **RF1.1** El usuario deberá poder autenticarse usando su cuenta de Google.  
- **RF1.2** Al iniciar sesión por primera vez, se registrará el ID de Google en la base de datos para identificar al usuario.

### RF2. Gestión de Grupos
- **RF2.1** El usuario podrá **crear un grupo** nuevo, asignándole:  
  1. Nombre del grupo.  
  2. Contraseña para restringir el acceso.
- **RF2.2** El usuario podrá **unirse a un grupo existente** indicando el nombre del grupo y la contraseña correspondiente.

### RF3. Registro de Pesos
- **RF3.1** El usuario podrá **introducir su peso** indicando una fecha determinada (por defecto, la fecha actual).  
- **RF3.2** El sistema debe **almacenar** esta información en la base de datos (Firebase), asociándola a:  
  1. ID del usuario.  
  2. Grupo al que pertenece.  
  3. Peso y fecha del registro.

### RF4. Visualización de Avances
- **RF4.1** El usuario podrá **visualizar el avance de todos los miembros** de su grupo en forma de “carrera”.  
  - La app mostrará quién va perdiendo más peso o bajando más rápidamente, según la lógica definida.  
- **RF4.2** El usuario podrá **consultar gráficas** con las pesadas históricas:  
  - Línea de tiempo con las distintas fechas y pesos.  
  - Comparativas con otros usuarios, si se requiere.

### RF5. Internacionalización
- **RF5.1** La aplicación deberá **soportar al menos dos idiomas**: español e inglés.  
- **RF5.2** El usuario podrá **cambiar el idioma** en tiempo de ejecución (en algún menú de ajustes o similar).

---

## 4. Requisitos de Datos y Backend

### 4.1 Almacenamiento de Datos
- **Firebase** como base de datos principal. Se almacenará:  
  1. **Información de usuario** (ID de Google, nombre o alias opcional).  
  2. **Información de grupo** (nombre, contraseña).  
  3. **Registros de peso** (fecha, valor de peso, usuario).
- **Todo en línea**: No se contempla almacenamiento offline.

### 4.2 Integraciones Externas
- **Inicio de sesión con Google** (OAuth).  
- Aparte de eso, **no se prevé usar otras APIs de terceros**.

### 4.3 Seguridad y Privacidad
- **Sin requisitos legales específicos** (no se gestionan datos especialmente sensibles).  
- La **contraseña de grupo** servirá para controlar quién puede unirse, pero no se requiere un cifrado complejo ni cumplimiento de normativas adicionales.  
- Los datos de usuario (ID de Google) se almacenarán en la base de datos para identificar cada cuenta.

---

## 5. Diseño de la Interfaz y Experiencia de Usuario (UX)

### 5.1 Lineamientos de Diseño
- **No existe un manual de marca** ni lineamientos de estilo predefinidos.  
- Se pueden utilizar **principios de Material Design** (propios de Flutter) o un diseño mínimo y limpio.

### 5.2 Animaciones y Transiciones
- Se solicitaron **animaciones ligeras** en la carga de datos y cuando se actualicen los gráficos.  
- El objetivo es mantener la interfaz visualmente agradable, sin recargar la aplicación.

### 5.3 Accesibilidad
- **Sin requisitos de accesibilidad** específicos (por ejemplo, no se exige cumplimiento de WCAG).

---

## 6. Plataformas y Despliegue

### 6.1 Plataforma Web
- El proyecto será desarrollado en **Flutter Web** y distribuido para su uso en navegadores modernos.  
- No existe una versión móvil nativa ni se contempla publicar en tiendas de apps.  
- **No se exige** versión mínima de sistemas operativos dado que se usará a través del navegador.

### 6.2 Hosting
- Se sugiere usar **Azure** para hospedar la aplicación estática de Flutter Web.  
- La base de datos residirá en **Firebase**.

---

## 7. Rendimiento y Escalabilidad

### 7.1 Volumen de Usuarios
- **3 a 5 usuarios iniciales**.  
- **2 o 3 operaciones diarias** aproximadas.

### 7.2 Escalabilidad
- **No se planea escalar** significativamente la aplicación.  
- No se contemplan planes de expansión futura o un gran volumen de usuarios.

### 7.3 Rendimiento
- Se espera que corra **de forma aceptable en dispositivos de gama media** (laptops, tablets, smartphones con navegadores recientes).

---

## 8. Requisitos No Funcionales

### 8.1 Usabilidad
- **Simplicidad** es un requisito clave. Se busca una interfaz intuitiva y directa.  
- Se realizarán **pruebas de usabilidad** informales durante el desarrollo.

### 8.2 Mantenibilidad
- El mantenimiento y actualizaciones estarán a cargo del **equipo de desarrollo**.  
- **Actualizaciones** se realizarán solo en caso de fallos o mejoras puntuales.

### 8.3 Internacionalización
- **Soporte bilingüe**: español e inglés.  
- **Cambio de idioma en tiempo de ejecución**.

### 8.4 Confiabilidad y Disponibilidad
- La aplicación depende de la conexión a internet (sin modo offline).  
- La alta disponibilidad no es prioritaria; bastará con la disponibilidad estándar de Firebase y Azure.

### 8.5 Seguridad
- **Inicio de sesión con Google** provee autenticación mínima.  
- **Contraseñas de grupo** para restringir el acceso.  
- Sin requisitos adicionales de cifrado o normativas como GDPR.

---

## 9. Cronograma y Recursos

### 9.1 Fechas y Plazos
- No hay **fecha de lanzamiento** definida.  
- No se aplicará la metodología de trabajo con sprints formales; se mantendrá un proceso de desarrollo **ágil y simple**.

### 9.2 Equipo de Desarrollo
- **2 a 3 programadores** encargados de:  
  - Desarrollo en Flutter Web.  
  - Configuración de Firebase y Azure.  
  - Pruebas unitarias e integración.  
- **No hay presupuesto** asignado, por lo que se prioriza el uso de servicios gratuitos o de bajo costo.

### 9.3 Pruebas y Documentación
- Se contempla la **creación de pruebas unitarias** y de integración básicas (principalmente para aprendizaje y práctica).  
- Documentación **sencilla pero completa**, centrada en:  
  - Arquitectura general.  
  - Flujo de uso.  
  - Pasos de despliegue.

---

## 10. Monetización y Funcionalidades Adicionales

### 10.1 Monetización
- **Sin planes de monetización** (ni publicidad, ni suscripciones, ni compras internas).

### 10.2 Notificaciones
- **No se contemplan notificaciones push** en esta fase.

### 10.3 Analíticas
- Se integrarán **Analytics** y **Crashlytics** para recopilar datos de uso y reportes de fallos.  
- Se mantendrán registros básicos de interacción de los usuarios para mejorar la experiencia.

### 10.4 Operación Offline
- **No** se contempla operación offline.  
- Toda la información se guarda y sincroniza únicamente en la nube (Firebase).

### 10.5 Aspectos Legales
- **No se detectan restricciones legales** especiales.  
- El almacenamiento de datos se considera mínimo y no se manejan datos sensibles (más allá de correo/ID de Google y peso).

---

## 11. Conclusión
Este documento presenta los requerimientos necesarios para desarrollar, con Flutter Web, una aplicación centrada en la **gestión de peso** de diferentes personas, promoviendo la motivación mediante la **gamificación** y la **competitividad amistosa**. Las especificaciones reflejan los objetivos del sistema, sus funcionalidades principales y las consideraciones técnicas esenciales.

### Próximos pasos:
1. Validar los requerimientos con todas las partes interesadas.  
2. Iniciar el diseño de la arquitectura de la app en Flutter (estructura de carpetas, organización de código, patrones de estado).  
3. Configurar Firebase y el entorno de hosting en Azure.  
4. Implementar y probar iterativamente cada uno de los módulos descritos (auth, gestión de grupos, registro de peso, visualizaciones, etc.).

Cualquier modificación que surja se documentará para mantener actualizado este **Documento de Requerimientos de Software (SRS)**.