# Proyecto

## Requerimientos principales

| ID | Requerimiento |
|---|---|
| RF_0001 – RF_0004 | Registro único con nombre, apellidos, edad (≥ 15), sexo, estatura (1.00–2.50 m), usuario único y contraseña cifrada con PBKDF2 |
| RF_0005, RF_0006 | Inicio de sesión obligatorio para calcular y consultar el historial |
| RF_0007 – RF_0009 | Captura del peso (> 0), cálculo y clasificación del IMC, registro con fecha |
| RF_0010, RF_0011 | IMC actual e historial en tabla, obtenidos de un servicio REST (JSON y XML) |
| RF_0012 – RF_0014 | Cierre de sesión, errores claros en formularios y API, aviso para usuarios de 15 a 17 años |

## Arquitectura

Patrón **MVC** con el modelo organizado en **Controller-Service-Repository**. Spring inyecta los servicios en los controladores y los repositorios en los servicios.

| Capa | Paquete | Clases |
|---|---|---|
| Vista | `WEB-INF/views` | login, registro, calculo, historial y error (.jsp) + fragmentos en `WEB-INF/includes` y `js/historial.js` |
| Controlador | `controlador` | LoginController, RegistroController, CalculoImcController, HistorialController, CerrarSesionController, AutenticacionInterceptor, ManejadorErroresWeb, FormularioRegistro, NoAutenticadoException, AccesoProhibidoException |
| Controlador REST | `controlador.rest` | HistorialRestController, UsuarioRestController, ClasificacionRestController, ManejadorErroresRest, Hipermedia |
| Modelo: servicio | `modelo.servicio` | UsuarioService, MedicionService, CalculadoraImc, ValidacionException, RecursoNoEncontradoException |
| Modelo: repositorio | `modelo.repositorio` | ConexionBd, UsuarioRepository, MedicionRepository, ClasificacionImcRepository, AccesoDatosException |
| Modelo: entidad | `modelo.entidad` | Usuario, Medicion, ClasificacionImc |
| Modelo: DTO | `modelo.dto` | RespuestaHistorial, RespuestaMedicion, RespuestaUsuario, RespuestaClasificaciones, SolicitudMedicion, Enlace, ErrorRespuesta |

Total: 35 clases Java (15 del controlador y 20 del modelo) y 5 vistas JSP.

## Base de datos `imcDb` (MySQL 8.0, 3FN)

| Tabla | Contenido | Restricciones |
|---|---|---|
| usuario | Datos del perfil y hash de la contraseña | PK, nombreUsuario único, CHECK de edad (15–120), sexo (M/F) y estatura (1.00–2.50) |
| medicion | Peso, IMC y fecha de cada cálculo | PK, FK a usuario con ON DELETE CASCADE, CHECK peso > 0 e IMC > 0, índice (idUsuario, fechaMedicion) |
| clasificacionImc | Catálogo de rangos de la OMS | PK, nombre único, CHECK imcMinimo < imcMaximo |

La clasificación de cada medición se obtiene con `INNER JOIN ... ON m.imc BETWEEN c.imcMinimo AND c.imcMaximo`, sin repetir el nombre en cada registro. La vista `vistaHistorialImc` reúne el historial con su clasificación.

## Servicio REST

JSON por defecto y XML con `Accept: application/xml` o `?formato=xml`. Cada respuesta incluye enlaces de hipermedia (`rel`, `href`, `metodo`) y los errores se responden con `ErrorRespuesta` en la misma representación.

| Recurso | Método | Respuesta |
|---|---|---|
| `/api/usuarios/{idUsuario}` | GET | 200 · 401 · 403 |
| `/api/usuarios/{idUsuario}/mediciones` | GET · POST | 200 · 201 + Location · 400 · 401 · 403 |
| `/api/usuarios/{idUsuario}/mediciones/actual` | GET | 200 · 404 |
| `/api/usuarios/{idUsuario}/mediciones/{idMedicion}` | GET · DELETE | 200 · 204 · 404 |
| `/api/clasificaciones[/{idClasificacion}]` | GET | 200 · 404 (público) |

## Ramas

| Rama | Contenido |
|---|---|
| `master` | Código final con el tag de la versión estable |
| `develop` | Avance 1 y todos los commits del desarrollo |
| `feature/usuarios` | Registro, sesión, interceptor y recurso REST de usuarios |
| `feature/clasificaciones` | Catálogo de la OMS y recurso REST de clasificaciones |
| `feature/mediciones` | Cálculo del IMC, historial y recurso REST de mediciones |

Cada rama de recurso se integró a `develop` con `merge --no-ff` sin borrarse.

## Diseño (Avance 1)

Los entregables del Avance 1 se conservan en la raíz del repositorio:

- [Diagramas - Evidencia](https://github.com/AL07075185/ImcWeb/tree/master/Diagramas%20-%20Evidencia): casos de uso, diagramas de clases y flujo de navegación.
- [Modelado - DB](https://github.com/AL07075185/ImcWeb/tree/master/Modelado%20-%20DB): diagrama EER y script del modelado.
- [Prototipo_ImcWeb_Figma](https://github.com/AL07075185/ImcWeb/tree/master/Prototipo_ImcWeb_Figma): pantallas del prototipo; también en [Figma](https://www.figma.com/proto/Sz7yUP2wbm8Poz5xtyAutd/ImcWeb?node-id=3-6&starting-point-node-id=3%3A6).

## Diagramas

Diagramas de clases y de la base de datos (elaborados en Draw.io).

### controladoresWeb

![controladoresWeb](https://github.com/AL07075185/ImcWeb/blob/master/docs/diagramas/controladoresWeb.png?raw=true)

### Controlador REST

![figB_controladoresRest](https://github.com/AL07075185/ImcWeb/blob/master/docs/diagramas/figB_controladoresRest.png?raw=true)

### Control de acceso y manejo de excepciones

![figC_accesoErrores](https://github.com/AL07075185/ImcWeb/blob/master/docs/diagramas/figC_accesoErrores.png?raw=true)

### Modelo: servicios y repositorios

![figD_modelo](https://github.com/AL07075185/ImcWeb/blob/master/docs/diagramas/figD_modelo.png?raw=true)

### Modelo: objetos de transferencia (DTO)

![figE_dto](https://github.com/AL07075185/ImcWeb/blob/master/docs/diagramas/figE_dto.png?raw=true)
