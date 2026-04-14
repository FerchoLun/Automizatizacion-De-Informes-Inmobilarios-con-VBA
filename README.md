# Automizatizacion-De-Informes-Inmobilarios-con-VBA
Desarrollo de un sistema  automaitzado que toma los datos desde excel, procesa informacion catastral y de linderos , y genera documentos en Word para describir propiedades inmobilarias. La solucion optimiza la creacion de informes, mejorando la eficiencia y reduciendo el error humano. 

# Descripcion del documento

Este proyecto consiste en una macro de VBA (Visual Basic for Applications), hecho por la entidad AMB Gestor Catastral Cartagena que permite la automatización de la generación de informes técnicos sobre propiedades inmobiliarias, extrayendo datos de una hoja de cálculo en Excel y generando un documento estructurado en Microsoft Word. La macro convierte áreas a texto en letras, gestiona los linderos de las propiedades y genera descripciones detalladas que incluyen referencias catastrales y geográficas.

## Reto

Inicialmente, el proceso de generación de reportes requería ejecutar la macro para cada predio de forma individual, lo que implicaba crear más de 20 documentos manualmente. Esto hacía el proceso repetitivo, lento y propenso a errores.

## Solución

Se modificó la lógica de la macro en VBA para:

- Detectar automáticamente múltiples tablas dentro de una hoja de Excel.
- Iterar sobre cada bloque de datos identificado.
- Generar un único documento de Word que consolida la información de todos los predios.
- Mantener la estructura y formato técnico requerido para cada descripción de linderos.

## Resultado

- Automatización completa del proceso de generación de reportes.
- Reducción significativa del tiempo operativo.
- Eliminación de tareas repetitivas y disminución de errores humanos.
