# Checklist de Tareas de Desarrollo

A continuación se presenta una **checklist** basada en el desglose de tareas (WBS) y el plan de implementación. Marca cada tarea cuando la hayas completado para llevar un seguimiento ordenado.

---

## Fase 0: Preparación y Configuración

- [ ] **Revisar y Analizar el SRS**  
  - [ ] Entender requisitos funcionales y no funcionales  
  - [ ] Alinear la visión técnica y de producto  
- [ ] **Configuración del Entorno**  
  - [ ] Instalar/actualizar Flutter SDK  
  - [ ] Verificar compatibilidad con Flutter Web  
  - [ ] Configurar IDE (VSCode, Android Studio o similar)  
- [ ] **Configuración de Herramientas**  
  - [ ] Crear repositorio (GitHub/GitLab/Bitbucket)  
  - [ ] Definir lineamientos de commits y ramas  
  - [ ] Configurar CI/CD (opcional)  

---

## Fase 1: Autenticación y Gestión de Usuarios

- [ ] **Integración con Google Sign-In**  
  - [ ] Configurar proyecto en Google Cloud Console  
  - [ ] Implementar flujo OAuth para Flutter Web  
  - [ ] Almacenar ID de usuario en Firebase  
- [ ] **Manejo de Sesión**  
  - [ ] Configurar persistencia de sesión (tokens/credenciales)  
  - [ ] Implementar funcionalidad de Logout  
- [ ] **Internacionalización Inicial (Autenticación)**  
  - [ ] Añadir soporte para inglés y español en pantallas de login  
  - [ ] Comprobar archivos de localización y textos traducidos  

---

## Fase 2: Gestión de Grupos

- [ ] **Creación y Estructura de Grupos**  
  - [ ] Definir modelo de datos en Firebase (colección `groups`)  
  - [ ] Implementar lógica para crear grupo (nombre, contraseña)  
- [ ] **Unirse a Grupos Existentes**  
  - [ ] Buscar grupo por nombre  
  - [ ] Validar contraseña de grupo  
  - [ ] Manejo de errores (grupo no encontrado, contraseña incorrecta)  
- [ ] **Pantalla de Selección de Grupo**  
  - [ ] Mostrar lista de grupos a los que el usuario pertenece  
  - [ ] Integrar textos multilenguaje (ES/EN)  

---

## Fase 3: Registro de Pesos

- [ ] **Modelo de Datos para Registros**  
  - [ ] Estructurar colección `weights` (campos: `userId`, `groupId`, `weight`, `date`)  
- [ ] **Formulario de Añadir Pesadas**  
  - [ ] Creación de la interfaz de ingreso de peso y fecha  
  - [ ] Validaciones (peso numérico, fecha no futura, etc.)  
- [ ] **Persistencia en Firebase**  
  - [ ] Guardar registro con referencia al usuario y grupo correspondientes  

---

## Fase 4: Visualización y Gamificación

- [ ] **Vista Global de Grupo (Carrera)**  
  - [ ] Obtener pesos de cada usuario en un grupo  
  - [ ] Calcular quién va perdiendo más peso (o avance más rápido)  
  - [ ] Diseñar interfaz de la “carrera”  
- [ ] **Gráficas Históricas**  
  - [ ] Implementar gráfica lineal para cada usuario  
  - [ ] (Opcional) Gráfica comparativa entre miembros  
- [ ] **Animaciones y Feedback**  
  - [ ] Añadir animaciones ligeras en carga de datos  
  - [ ] Mostrar indicadores de progreso o loading cuando sea necesario  

---

## Fase 5: Internacionalización Completa

- [ ] **Configuración de Localización**  
  - [ ] Preparar archivos de traducción (`.arb`, `.json` o similares)  
  - [ ] Verificar soporte de `flutter_localizations` / `intl`  
- [ ] **Validación de Idioma en Toda la App**  
  - [ ] Comprobar que cada texto se traduzca correctamente  
  - [ ] Permitir al usuario cambiar el idioma en tiempo de ejecución  

---

## Fase 6: Despliegue y Configuración de Hosting

- [ ] **Despliegue en Firebase/Azure**  
  - [ ] Generar build de Flutter Web (`flutter build web`)  
  - [ ] Configurar hosting en Azure (o Firebase Hosting)  
- [ ] **Configuración de Dominios** (opcional)  
  - [ ] Enlazar dominio personalizado  
  - [ ] (Opcional) Configurar SSL/TLS  
- [ ] **Pruebas de Acceso Post-Despliegue**  
  - [ ] Verificar que la aplicación sea accesible públicamente  
  - [ ] Probar en varios navegadores  

---

## Fase 7: Pruebas e Iteraciones Finales

- [ ] **Pruebas Unitarias**  
  - [ ] Crear tests para modelos (User, Group, etc.)  
  - [ ] Crear tests para servicios (AuthService, GroupService, etc.)  
- [ ] **Pruebas de Integración**  
  - [ ] Verificar flujos: alta de usuario + creación de grupo + añadir peso  
  - [ ] Comprobar comunicación con Firebase  
- [ ] **Pruebas de UI e Internacionalización**  
  - [ ] Asegurar que los textos cambian de EN a ES sin errores  
  - [ ] Confirmar usabilidad en pantallas principales  
- [ ] **Corrección de Bugs y Ajustes**  
  - [ ] Documentar y resolver incidencias detectadas en pruebas  
  - [ ] Revisar de nuevo la funcionalidad tras cada corrección  
- [ ] **Documentación Final**  
  - [ ] Actualizar README, guías de instalación y uso  
  - [ ] Preparar notas de lanzamiento (opcional)

---

## Mantenimiento Posterior (Continuo)

- [ ] **Monitorización**  
  - [ ] Revisar logs y analíticas (Analytics, Crashlytics)  
  - [ ] Detectar posibles errores o problemas de rendimiento  
- [ ] **Actualización de Dependencias**  
  - [ ] Mantener versiones de Flutter y librerías al día  
- [ ] **Soporte y Mejoras**  
  - [ ] Considerar retroalimentación de usuarios  
  - [ ] Implementar nuevas características (si procede)  
