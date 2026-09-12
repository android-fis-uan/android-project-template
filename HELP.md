# Plantilla de proyecto

Esta plantilla permite iniciar un proyecto Android con una estructura básica de documentación y flujos de integración continua.

Incluye:

- Documentación inicial del proyecto.
- Flujos de trabajo de GitHub Actions para Android, Flutter, React Native y Unity.
- Compilación automática de aplicaciones.
- Pruebas automatizadas mediante Firebase Test Lab.

## Requisitos previos

- Android Studio
- Git
- Cuenta de GitHub
- Cuenta de Firebase

## Inicio rápido

Para usar esta plantilla:

1. Cree un repositorio nuevo a partir de esta plantilla siguiendo la [documentación oficial de GitHub](https://docs.github.com/es/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template).
1. Clone el repositorio localmente
1. Al crear proyecto desde Android Studio **asegúrese de seleccionar la carpeta donde clono este repositorio como carpeta para su proyecto**
1. Actualice el archivo README para incluir la información de su proyecto

Al realizar un `push`, GitHub Actions ejecutará automáticamente el flujo de trabajo correspondiente. El resultado aparecerá junto al commit con un icono de éxito ✅ o de fallo ❌, y permitirá consultar el detalle de compilación y de pruebas.

## Configuración de integración continua

Este proyecto ya tiene habilitados distintos flujos de trabajo ([workflows](.github/workflows)) de integración continua para compilar y probar de forma automática su aplicación. Puede borrar los flujos de trabajo que no necesite y dejar solo el que aplica a la tecnología que esta usando.

Los flujos de trabajo disponibles son:

1. [android.yml](.github/workflows/android.yml): Para proyectos de Android Studio usando Kotlin.

1. [flutter.yml](.github/workflows/flutter.yml): Para proyectos de Android Studio o Visual Code usando Flutter.

1. [react-native.yml](.github/workflows/react-native.yml): Para proyectos de React Native usando Node.

1. [unity.yml](.github/workflows/unity.yml): Para videojuegos creados usando Unity.

   Este flujo requiere que se configuren tres secrets en su repositorio para funcionar. Estos secrets tienen la información de su licencia de Unity para poder compilar el proyecto. Esta información es privada.

   - UNITY_LICENSE: documento JSON con la información de su licencia
   - UNITY_EMAIL: el correo con el que se ha registrado en Unity
   - UNITY_PASSWORD: su contraseña de acceso a Unity

   Puede encontrar más información sobre como configurar estas variables en este [link](https://game.ci/docs/github/activation).

## Configuración de Firebase Test Lab

Puede ejecutar la aplicación instalando el APK generado en Test Lab de Firebase de manera que se asegure de que la aplicación además de generarse correctamente, tiene un funcionamiento básico correcto (sanity test). **Por defecto esta tarea fallara si no esta configurada**.

Para configurar esta tarea siga los siguientes pasos:

1. Cree un nuevo proyecto en [Firebase Test Lab](https://console.firebase.google.com/)
1. Generar una nueva llave privada desde Firebase desde el menú `Project Overview -> Project Settings -> Service Accounts`
1. Crear un secret llamado `GCP_FIREBASE_CREDENTIALS` en su repositorio de GitHub en el menú `Settings -> Secrets and Variables -> Actions`
1. Asignar el rol de `Project -> Editor` a su cuenta de servicio de Firebase (e.g. firebase-adminsdk-nzppq@myproject-12ac0.iam.gserviceaccount.com) en la [página principal de IAM](https://console.cloud.google.com/iam-admin/iam)
1. Habilitar el API Cloud Tool Results para el proyecto desde la [consola de Google Cloud](https://console.cloud.google.com/apis/api/toolresults.googleapis.com/)

Luego de hacer esto la tarea de Firebase Test Lab disponible en cualquier de los dos workflows comenzara a funcionar.

> [!CAUTION]
> **Seguridad**
>
> Tenga en cuenta las siguientes recomendaciones de seguridad:
>
> - No subir credenciales o tokens al repositorio
> - Usar secretos de Github
