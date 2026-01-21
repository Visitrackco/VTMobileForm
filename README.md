# VT MOBILE FORM

Proyecto móvil Visitrack

## Comencemos

Esta es una aplicación para gestionar los formularios realizados en la plataforma web de Visitrack, aquí el usuario podrá diligenciar cada formato basado en la configuración establecida del proceso.

## Versiones

### Versión actual

####  0.2.101 

#### *Funcionalidad Diamante*
    
- Se implementa la lógica personalziada de fechas dentro de los FTY de tipo DATE contemplando las siguientes condicionales:

    * Solo si la empresa actual es de companyID 2030
    * Que el campo date con el que interactua el usuario al darle click contenga un ID interno ***U9Hzr1h6u0***
    * Buscará dentro de la actividad actual el campo de tipo date con id ***FmeoAydcrk***
    * Se convierte en una variable de tipo ***DateTime*** y se le agregan 5 días
    * Se pasa esa variable como parámetro a la clase DatePicker que lanza el alert con el calendario para tomar esa fecha como initial value y firstDate

---

####  0.2.100 

#### *Funcionalidad Brillantex*
    
- Se agrega configuración del formualrio de inspección de aseo hospitalario habitaciones, teniendo en cuenta los estados y el envio de correos.


#### *FTY DATE - DATETIME*
    
- Se implementa la posibildiad de seleccionar fechas desde 1900 en los campos de fecha y fecha/hora dentro de cada formulario en Visitrack, esto incluyendo también los MasterDetails

#### *FTY HyperLink*
    
- Se añade la property [ANSWERGUID] como clave para el llamado del GUID de la actividad en las url que se abren desde los campos de hyperlink






- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
