## MITyCLibXAdES

#### ¿Qué es MITyCLibXAdES?

MITyCLibXADES es una librería que proporciona la funcionalidad necesaria para el manejo de ficheros con metadatos tipo XML, uso de certificados, y para la construcción de firmas electrónicas XAdES, así como para su validación. Todas las firmas generadas son de acuerdo a las especificaciones definidas por el ETSI (European Telecommunications Standards Institute).

#### Ejemplos de uso

Mediante los siguientes ejemplos, que se distribuyen con el código fuente de la librería, se pretende mostrar algunas de las funcionalidades más comunes que un integrador puede necesitar de la librería MITyCLibXAdES.

Actualmente existen tres tipos de ejemplos que se distribuyen con el código fuente de la librería:

- Ejemplos de diferentes tipos de firma XML:

  - [Firma Detached](Ejemplo-de-firma-Detached)
  - [Firma Enveloped](Ejemplo-de-firma-Enveloped)
  - [Firma Enveloping](Ejemplo-de-firma-Enveloping)
  - [Firma Internally-detached](Ejemplo-de-firma-Mixta)

  Para simplificar, los ejemplos anteriores usarán el formato XAdES-BES

- Ejemplos de diferentes formatos de firma XML:

  - [Firma XAdES-BES](Ejemplo-de-firma-XAdES-BES)
  - [Firma XAdES-T](Ejemplo-de-firma-XAdES-T)
  - [Firma XAdES-C](Ejemplo-de-firma-XAdES-C)
  - [Firma XAdES-X](Ejemplo-de-firma-XAdES-X)
  - [Firma XAdES-XL](Ejemplo-de-firma-XAdES-XL)
  - [Firma XAdES-EPES](Ejemplo-de-firma-XAdES-EPES)

  Salvo las firmas EPES, que aplican sobre cualquiera de los demás formatos, cada formato de firma se aplica sobre los demás siguiendo un orden jerárquico, y por lo tanto, para cada tipo de firma aplica lo mencionado en los anteriores.

  Para simplificar, todos los ejemplos anteriores usarán el tipo enveloped.

- Ejemplos de validaciones de firma XML:

  - [Validación básica de una firma](Ejemplo-de-validación-básica-de-una-firma)
  - [Validación completa de una firma](Ejemplo-de-validación-completa-de-una-firma)

Los dos primeros tipos de ejemplos están relacionados con firmas. Puesto que todos los ejemplos serán muy parecidos es necesario conocer previamente un [ejemplo genérico de firma](Ejemplo-de-firma-XML-genérica), sin importar que tipo y/o formato se esté utilizando.

El objetivo de los ejemplos es que sean fáciles de entender y autocontenidos. Por este motivo, aspectos tales como la configuración, la gestión de errores o los mensajes de logs no se han tenido en cuenta.