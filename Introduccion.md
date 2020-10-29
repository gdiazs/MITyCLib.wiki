## MITyCLibXAdES

#### ¿Qué es MITyCLibXAdES?

MITyCLibXADES es una librería que proporciona la funcionalidad necesaria para el manejo de ficheros con metadatos tipo XML, uso de certificados, y para la construcción de firmas electrónicas XAdES, así como para su validación. Todas las firmas generadas son de acuerdo a las especificaciones definidas por el ETSI (European Telecommunications Standards Institute).

#### Ejemplos de uso

Mediante los siguientes ejemplos, que se distribuyen con el código fuente de la librería, se pretende mostrar algunas de las funcionalidades más comunes que un integrador puede necesitar de la librería MITyCLibXAdES.

Actualmente existen tres tipos de ejemplos que se distribuyen con el código fuente de la librería:

- Ejemplos de diferentes tipos de firma XML:

  - [Firma Detached](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/integrator-guide/detached-sign.html)
  - [Firma Enveloped](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/integrator-guide/enveloped-sign.html)
  - [Firma Enveloping](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/integrator-guide/enveloping-sign.html)
  - [Firma Internally-detached](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/integrator-guide/internally-detached-sign.html)

  Para simplificar, los ejemplos anteriores usarán el formato XAdES-BES

- Ejemplos de diferentes formatos de firma XML:

  - [Firma XAdES-BES](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/integrator-guide/xades-bes-sign.html)
  - [Firma XAdES-T](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/integrator-guide/xades-t-sign.html)
  - [Firma XAdES-C](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/integrator-guide/xades-c-sign.html)
  - [Firma XAdES-X](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/integrator-guide/xades-x-sign.html)
  - [Firma XAdES-XL](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/integrator-guide/xades-xl-sign.html)
  - [Firma XAdES-EPES](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/integrator-guide/xades-epes-sign.html)

  Salvo las firmas EPES, que aplican sobre cualquiera de los demás formatos, cada formato de firma se aplica sobre los demás siguiendo un orden jerárquico, y por lo tanto, para cada tipo de firma aplica lo mencionado en los anteriores.

  Para simplificar, todos los ejemplos anteriores usarán el tipo enveloped.

- Ejemplos de validaciones de firma XML:

  - [Validación básica de una firma](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/index.html#integrator-guidebasic-validation.html)
  - [Validación completa de una firma](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/index.html#integrator-guidecomplete-validation.html)

Los dos primeros tipos de ejemplos están relacionados con firmas. Puesto que todos los ejemplos serán muy parecidos es necesario conocer previamente un [ejemplo genérico de firma](https://web.archive.org/web/20151108060654/http://oficinavirtual.mityc.es:80/componentes/mityclibxades/index.html#integrator-guidegeneric-sign.html), sin importar que tipo y/o formato se esté utilizando.

El objetivo de los ejemplos es que sean fáciles de entender y autocontenidos. Por este motivo, aspectos tales como la configuración, la gestión de errores o los mensajes de logs no se han tenido en cuenta.