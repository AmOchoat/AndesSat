# AndesSat

Modelo de referencia del taller **Modelado de un CubeSat con Capella y Arcadia**. Contiene el caso AndesSat-1 modelado de principio a fin con el método Arcadia en Capella. También reúne, en la carpeta [`Documentos/`](Documentos/), los PDF que se usan durante el taller.

## El caso AndesSat-1

AndesSat-1 es un CubeSat 3U de observación terrestre. Las entidades ambientales de la región necesitan imágenes ópticas frecuentes y de bajo costo de sus zonas de interés, para detectar cambios como la deforestación. La misión es adquirir esas imágenes y entregarlas a través de una estación terrena universitaria, con energía limitada, pases cortos sobre la estación y subsistemas comerciales.

El modelo recorre las cinco perspectivas de Arcadia:

| Perspectiva | Pregunta que responde |
|---|---|
| Análisis Operacional (OA) | ¿Qué deben lograr los usuarios? |
| Análisis del Sistema (SA) | ¿Qué debe hacer el sistema? |
| Arquitectura Lógica (LA) | ¿Cómo se organiza por dentro? |
| Arquitectura Física (PA) | ¿Con qué se construye? |
| Desglose del producto (EPBS) | ¿Qué se compra y qué se fabrica? |

## Contenido del repositorio

| Archivo o carpeta | Qué es |
|---|---|
| `AndesSat.capella` | El modelo: elementos, relaciones y perspectivas. |
| `AndesSat.aird` | Las representaciones: diagramas y su presentación. Es el archivo que se abre en Capella. |
| `AndesSat.afm`, `.project`, `.settings/` | Metadatos del proyecto de Capella. No se editan a mano. |
| `Documentos/` | Los PDF del taller (ver abajo). |

## Documentos del taller

Los PDF del taller se comparten en la carpeta [`Documentos/`](Documentos/) de este repositorio:

- **Guía de preparación:** cómo instalar Capella 7.1.0 y abrir este modelo antes del taller.
- **Enunciado del problema:** el contexto del caso AndesSat-1.
- **Documento del taller:** el paso a paso que se sigue durante la sesión.

Para descargar un PDF, abrirlo en GitHub y pulsar el botón de descarga. También se puede descargar todo el repositorio con `Code` > `Download ZIP`.

## Requisitos

Se necesita **Capella 7.1.0**, exactamente esa versión: el modelo está hecho con ella, y otra versión puede pedir una migración o no abrirlo. Se descarga desde la [página de la versión 7.1.0 en GitHub](https://github.com/eclipse-capella/capella/releases/tag/v7.1.0). La guía de preparación explica la instalación en Windows, macOS y Linux.

## Cómo abrir el modelo

1. Descargar el repositorio con `Code` > `Download ZIP` y descomprimirlo en una ruta corta (por ejemplo, `C:\Capella\AndesSat`).
2. En Capella, ir a `File` > `Import` > `General` > `Existing Projects into Workspace` y pulsar `Next`.
3. En `Select root directory`, elegir la carpeta descomprimida. Debe aparecer el proyecto **AndesSat** marcado. Pulsar `Finish`.
4. Si la pantalla de bienvenida de Capella sigue abierta, cerrarla con la X de su pestaña.
5. En el Project Explorer, desplegar **AndesSat** y hacer doble clic en `AndesSat.aird`.

Si el modelo se abre sin pedir migración y se ven sus carpetas (Operational Analysis, System Analysis…), todo está listo.
