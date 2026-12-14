# MediAI Senior

Aplicación web que ayuda a los adultos mayores a tomar bien sus medicinas. La persona le toma una foto a su receta médica, confirma lo que la aplicación leyó y desde ahí sabe qué le toca y a qué hora, con letra grande, frases cortas y voz.

- **Demo en línea:** https://mediai-senior-frontend.amplify.app
- **Video:** https://youtu.be/N0AukZRQkdg

## Cómo está organizado

Este es el **repositorio padre**. No contiene el código de la aplicación: reúne el frontend y el backend como **submódulos de Git** y registra qué commit de cada uno va junto.

| Carpeta | Repositorio | Contenido |
|---|---|---|
| `frontend/` | [MediAI_Senior_Frontend](https://github.com/brittanypallasco2003/MediAI_Senior_Frontend) | Interfaz web en React |
| `backend/` | [MediAI_Senior_Backend](https://github.com/brittanypallasco2003/MediAI_Senior_Backend) | API en Java e infraestructura de AWS |
| `docs/` | Este repositorio | Diagrama de arquitectura |

Para descargar todo:

```bash
git clone --recurse-submodules https://github.com/brittanypallasco2003/MediAI_Senior.git
```

Los demás comandos, el manejo de ramas y los problemas frecuentes están en [Instrucciones para trabajar con los submódulos](INSTRUCCIONES_SUBMODULOS.md).

## Arquitectura

La aplicación es *serverless*: no hay servidores que administrar. El backend está en la Región `us-east-2` (Ohio).

![Arquitectura de MediAI Senior en AWS: la app web usa Amplify, Cognito, API Gateway y S3; las funciones Lambda usan Bedrock, Polly, DynamoDB y CloudWatch](docs/arquitectura-aws.png)

### Recorrido de una receta

1. La persona abre la aplicación, publicada en Amplify, e inicia sesión con Cognito.
2. La aplicación pide a la API un enlace firmado y sube la foto directo a S3.
3. Lambda toma la foto de S3 y se la envía a Amazon Nova Pro, en Bedrock, que **solo transcribe** lo que está escrito.
4. El código Java comprueba los datos contra el texto transcrito y prepara las frases. Si la foto no se entiende, pide otra en vez de suponer.
5. La persona confirma que la lectura es correcta y, si hace falta, dice cuándo es la primera toma. Java calcula las demás horas y la receta queda activa en DynamoDB.
6. La persona consulta qué le toca y marca cada toma. Polly convierte en audio las frases de cada paso.

El modelo de inteligencia artificial no calcula horas ni fechas, ni da consejos médicos: los cálculos los hace el código Java con reglas fijas, cubiertas por tests.

## Backend

### Servicios de AWS

| Servicio | Para qué se usa |
|---|---|
| **Amazon API Gateway** | Recibe las peticiones (API HTTP) y valida el token de la sesión |
| **AWS Lambda** | Ejecuta el código Java en dos funciones: la API y la que asigna el rol a cada cuenta nueva |
| **Amazon Bedrock** | Amazon Nova Pro transcribe la foto de la receta. Un *guardrail* filtra contenido dañino |
| **Amazon Polly** | Genera el audio en español |
| **Amazon DynamoDB** | Guarda las recetas y las tomas |
| **Amazon S3** | Guarda las fotos durante 7 días y los audios durante 30 días, en un bucket privado |
| **Amazon Cognito** | Cuentas e inicio de sesión con correo y contraseña |
| **Amazon CloudWatch** | Guarda los registros de las dos funciones durante 30 días |
| **AWS CloudFormation** | Crea y actualiza estos servicios a partir del template de AWS SAM |

### Tecnologías

| Tecnología | Uso |
|---|---|
| **Java 25** | Lenguaje del backend, en Lambda con SnapStart para reducir el tiempo de arranque |
| **Gradle** | Dependencias, compilación y tests |
| **AWS SAM** | Infraestructura como código, en `template.yml` |
| **AWS SDK para Java 2.x** | Comunicación con los servicios de AWS |
| **Jackson** | Lectura y escritura de JSON |
| **JUnit 5 y DynamoDB Local** | Tests, sin necesidad de una cuenta de AWS |
| **GitHub Actions** | Tests y despliegue automáticos |

### Organización del código

El backend sigue una **arquitectura hexagonal**: las reglas del negocio no dependen de AWS.

| Capa | Contenido |
|---|---|
| `domain/` | Reglas puras: horas de las tomas, vigencia, comparación de medicinas y frases |
| `application/` | Casos de uso y las interfaces (*puertos*) de lo que necesitan de afuera |
| `infrastructure/` | Entradas de Lambda y adaptadores de Bedrock, DynamoDB, S3, Polly y Cognito |

Las rutas de la API y los pasos para probar y desplegar están en el [README del backend](https://github.com/brittanypallasco2003/MediAI_Senior_Backend#readme).

## Frontend

Aplicación web en **React 19** con **Vite**. Usa la librería `aws-amplify` para iniciar sesión con Cognito y se publica en **AWS Amplify Hosting**. Incluye ajustes de tamaño de letra, contraste y lectura en voz alta.

También funciona con datos de ejemplo, sin conectarse al backend. Los pasos están en el [README del frontend](https://github.com/brittanypallasco2003/MediAI_Senior_Frontend#readme).

## Despliegue

Cada submódulo se despliega desde su propio repositorio. Un cambio en este repositorio padre no despliega nada.

| Parte | Cuándo | Cómo |
|---|---|---|
| Frontend | Al actualizar `dev` | Amplify compila y publica |
| Backend | Al actualizar `dev` o `main` | GitHub Actions pasa los tests, construye con SAM y actualiza la pila de CloudFormation |
