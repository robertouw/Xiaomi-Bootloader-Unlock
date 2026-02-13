# Xiaomi-Bootloader-Unlock

## Antes de iniciar el proceso:

- Tener una cuenta Mi creada e iniciada en el teléfono

- Tener la cuenta Mi vinculada al dispositivo

- Activar Opciones de Desarrollador

- Activar Desbloqueo OEM

- Vincular la cuenta en "Estado de Mi Desbloqueo"

- Tener drivers USB instalados en el PC

## Herramientas utilizadas

- **Mi Unlock Tool** (para desbloquear bootloader)  
  [Descargar aquí](https://en.miui.com/unlock/download_en.html)

- **MiDriver** (drivers USB necesarios para que el PC detecte el dispositivo)  
  [Descargar aquí](https://drive.google.com/file/d/1y3dmpdT2EEXuKzZeF5HhvdJFzOS-U6pH/view)

- **MiFlash** (para instalar drivers o ROMs)  
  [Descargar aquí](https://xiaomiflashtool.com/)

## Proceso Realizado

**1. Activar Opciones de Desarrollador**

- Configuración → Acerca del teléfono → Presionar varias veces en Versión MIUI (En otras marcas suele ser en “Número de compilación”)

**2. Activar Desbloqueo OEM**

- Configuración → Ajustes adicionales → Opciones de desarrollador → Activar Desbloqueo OEM

**3. Vincular Cuenta Mi al Dispositivo**

- Opciones de desarrollador → Estado de Mi Desbloqueo → Agregar cuenta y dispositivo. Recomendado hacerlo con datos móviles

**4. Instalar Drivers**

- Abrir MiFlash → Pestaña Drivers → Install → Aceptar advertencias del sistema.

**5. Preparar Mi Unlock Tool**
- Abrir Mi Unlock Tool → Sign In → Iniciar sesión con la misma cuenta Mi.

**6. Entrar en Modo Fastboot**

- Conectar celular al PC
- Apagar dispositivo
- Encender manteniendo Power + Volumen Abajo

**7. Desbloquear Bootloader**

- Abrir Mi Unlock Tool
- Seleccionar dispositivo
- Presionar Unlock
- Esperar finalización


## Problema Común: Fastboot no detecta el dispositivo

Durante el proceso, me encontré con que mi PC no reconocía el dispositivo en modo Fastboot: Con fastboot devices no aparecía nada

## Solución que funcionó:

- Descargar MiDriver.rar y descomprimirlo
- Abrir Administrador de dispositivos en Windows
- En “Otros dispositivos”, aparecía Android con un símbolo de alerta
- Click derecho → Actualizar controlador → Buscar controladores en mi equipo → Seleccionar la carpeta con el MiDriver
- El dispositivo fue detectado correctamente y fastboot devices mostró el teléfono
