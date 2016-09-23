## Introducción

Este proyecto usa Box2D con LibGDX, el cual viene dentro de Gradle.

## Dependencias
* Android SDK
* Java SE 8

## Instrucciones de instalación de dependencias

Para instalar el proyecto se requiere tener Android SDK (https://developer.android.com/studio/index.html#downloads).

Al descargarlo, se requiere seleccionar

* Android SDK Build-tools Rev. 23.0.1
* Android 6.0 (API 23) > SDK Platform

Finalmente, se requiere crear un archivo _local.properties_ en la carpeta _root_ del proyecto, con el siguiente contenido:
`sdk.dir=/opt/android-sdk`

Nota: Cambiar `/opt/android-sdk/` por el lugar donde fue instalado Android SDK.

## Importación del proyecto (Eclipse IDE)

En el _Workspace_ elegido, importar el proyecto como **Gradle Project**. El proceso es (casi) automático, por lo que solo hay que hacer Next hasta que Eclipse descargue los JAR de Gradle.

## Configuración del proyecto (Eclipse IDE):

Para poder correr `DesktopLauncher.java` donde aparece el _main_ del proyecto, se debe ir a Run > Run Configurations, y en la sección _Arguments_ hay que poner un _Working Directory_ distinto, para este caso, `$ROOT_DE_ATK/android/assets`.
