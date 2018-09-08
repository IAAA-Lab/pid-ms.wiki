Este documento recoge ideas expuestas publicadas en la [FAQ de INSPIRE](https://inspire.ec.europa.eu/implementation-identifiers-using-uris-inspire-%E2%80%93-frequently-asked-questions/59309) sobre URI adaptadas a la experiencia en España junto con otras ideas recogidas de la discusión con publicadores de datos. Este documento está pensado para la extensión por lo que cualquier sugerencia de mejora/cambio hágala mediante la creación de una [Issue](https://github.com/IAAA-Lab/pid-ms/issues/new).

- [¿Por qué INSPIRE recomienda usar URI del esquema http para implementar identificadores?](#por-qu%C3%A9-inspire-recomienda-usar-uri-del-esquema-http-para-implementar-identificadores)
- [¿Cuáles son los beneficios de las URI?](#cuáles-son-los-beneficios-de-las-uri)
- [¿Cómo se codifican los diferentes identificadores que se utilizan en INSPIRE?](#cómo-se-codifican-los-diferentes-identificadores-que-se-utilizan-en-inspire)
- [¿Cuál es el papel de los URI en los servicios de descarga?](#cuál-es-el-papel-de-los-uri-en-los-servicios-de-descarga)
- [¿Qué otros tipos de recursos se identifican utilizando URI?](#qué-otros-tipos-de-recursos-se-identifican-utilizando-uri)
- [¿Podemos ver ejemplos concretos del uso de URI en INSPIRE?](#podemos-ver-ejemplos-concretos-del-uso-de-uri-en-inspire)
- [¿Quién asigna los URI?](#quién-asigna-los-uri)
- [¿Va a existir alguna infraestructura a nivel UE para asignar URI?](#va-a-existir-alguna-infraestructura-a-nivel-ue-para-asignar-uri)
- [¿Cuál es el mecanismo a nivel de España?](#cuál-es-el-mecanismo-a-nivel-de-españa)
- [¿Qué hacer mientras que no exista un mecanismo nacional de asignación de URI?](#qué-hacer-mientras-que-no-exista-un-mecanismo-nacional-de-asignación-de-uri)
- [¿Cómo nos afecta la NTI de Reutilización de Recursos de Información?](#cómo-nos-afecta-la-norma-técnica-de-interoperabilidad-de-reutilización-de-recursos-de-información)
- [¿Puedo usar el nombre de una organización en el espacio de nombres?](#puedo-usar-el-nombre-de-una-organización-en-el-espacio-de-nombres)
- [¿Puedo usar el nombre de una organización en el identificador local?](#puedo-usar-el-nombre-de-una-organización-en-el-identificador-local)
- [¿Puedo usar identificadores temáticos para implementar los identificadores de objetos espaciales?](#puedo-usar-identificadores-temáticos-para-implementar-los-identificadores-de-objetos-espaciales)
- [¿Los URI llevan metadatos?](#los-uri-llevan-metadatos)
- [¿Puedo versionar URI?](#puedo-versionar-uri)
- [¿Puede cambiar la estructura de URI en el futuro?](#puede-cambiar-la-estructura-de-uri-en-el-futuro)
- [¿Usar URI significa que no puedo proteger mis datos de descargas no autorizadas?](#usar-uri-significa-que-no-puedo-proteger-mis-datos-de-descargas-no-autorizadas)
- [¿Qué formato obtengo cuando se resuelve una URI?](#qué-formato-obtengo-cuando-se-resuelve-una-uri)
- [¿Cómo usarán los usuarios mis datos con URI?](#cómo-usarán-los-usuarios-mis-datos-con-uri)
- [El servicio de descubrimiento INSPIRE está diseñado para localizar conjuntos de datos: ¿cómo encontrará un usuario un objeto espacial discreto utilizando un URI?](#el-servicio-de-descubrimiento-inspire-está-diseñado-para-localizar-conjuntos-de-datos-cómo-encontrará-un-usuario-un-objeto-espacial-discreto-utilizando-un-uri)

***

# ¿Por qué INSPIRE recomienda usar URI del esquema http para implementar identificadores?

Originalmente la implementación de INSPIRE no estaba restringida a la Web por lo que se consideraron otros mecanismo de identificación. [Ahora no hay expectativa de que se utilice una red diferente a la Web en INSPIRE](https://inspire.ec.europa.eu/implementation-identifiers-using-uris-inspire-%E2%80%93-frequently-asked-questions/59309). En la Web la información se referencia mediante URI del esquema http. Por lo tanto, para que INSPIRE pueda ser interoperable con otras infraestructuras de información, en particular en el contexto del gobierno electrónico, el uso de URI del esquema http se considera prudente.

No es obligatorio que cualquier http URI se resuelva a una representación del recurso INSPIRE identificado, sin embargo se considera una buena práctica para algunos tipos de recursos INSPIRE como los objetos espaciales.

# ¿Cuáles son los beneficios de las URI?

Se considera que son relativamente fáciles de implementar en la Web. La integración de INSPIRE en la Web favorece la reutilización de datos espaciales de INSPIRE por parte de otras comunidades en la medida que se utilizan tecnologías y protocolos familiares.

El diseño adecuado de esquema URI utilizado para INSPIRE es importante para respaldar su sostenibilidad a lo largo del tiempo. Ejemplos de diseño se pueden encontrar en el [D2.5 Anexo H (informativo) Implementation of Identifiers using URIs in INSPIRE](http://inspire.ec.europa.eu/documents/Data_Specifications/D2.5_v3.4rc3.pdf).

# ¿Cómo se codifican los diferentes identificadores que se utilizan en INSPIRE?

En el formato GML:
* En la propiedad `gml:identifier` de cada objeto espacial o conjunto de datos como una URI.
* Como atributos `inspireId` del objeto espacial usando el tipo de datos `base:identifier`.
* Si es un identificador temático (identificador de un fenómeno del mundo real) se codifican como atributos del objeto espacial usando el tipo de datos `base2:ThematicIdentifiers`

Está todavía en discusión si se mantiene o se descarta la propiedad `inspireId` en el formato GML.

En otros formatos la codificación de los identificadores tendrá que ser especificada caso por caso dependiendo de las características propias del formato.

# ¿Cuál es el papel de los URI en los servicios de descarga?

Los URI se utilizan para identificar y localizar conjuntos de datos espaciales. Resolver un URI que identifique a un conjunto de datos espaciales debería dar como resultado la descarga de archivos que los representan. 

En el caso de que se pueda proporcionar el mismo conjunto de datos, por ejemplo, en múltiples sistemas de referencia de coordenadas o idiomas hay dos estrategias que pueden ser combinadas:
* _Múltiples URI por recurso_. Cada URI identifica una representación con unas características concretas.
* _Negociación de contenidos_. El servidor devuelve la representación más adecuada del recurso identificado por la URI basado en las preferencias suministradas por el cliente (tipo de formato, idiomas, etc.)

Además de descargar conjuntos de datos, se recomienda que los servicios de descarga de INSPIRE también proporcionen acceso a objetos espaciales individuales, en cuyo caso resolver el URI de un objeto espacial devolverá una representación de dicho objeto espacial. Los detalles de la implementación, por diseño del protocolo http, son  transparentes para el cliente, pero pueden, por ejemplo, implementarse mediante un la redirección  a una consulta `GetFeatureById` a un servicio de descarga INSPIRE basado en la especificación WFS.

# ¿Qué otros tipos de recursos se identifican utilizando URI?

Hay una serie de recursos compartidos en INSPIRE que son referenciados en distintas partes de INSPIRE. Estos recursos generalmente se mantienen en un registro y se identifican mediante URI, por ejemplo:
* Valores de un la lista de códigos, http://inspire.ec.europa.eu/codelist/countrycode/de
* Sistemas de referencia por coordenadas, http://www.opengis.net/def/crs/EPSG/0/4258

# ¿Podemos ver ejemplos concretos del uso de URI en INSPIRE?

Varios estados miembro están trabajando en el uso de URI en INSPIRE, por ejemplo:
* España: [Política Común de URI Persistentes para INSPIRE en España (2017)](http://www.idee.es/resources/documentos/PoliticaPID_CODIIGE.PDF)
* Finland: [JHS 193 Unique identifiers of geographic data (2016)
](http://docs.jhs-suositukset.fi/jhs-suositukset/JHS193_en/JHS193_en.html)
* France: [Guide sur les identifiants de ressource uniques (2016)](http://cnig.gouv.fr/wp-content/uploads/2016/02/GuideIRU-corrig%C3%A9-v2.pdf)
* Reino Unido: [Designing URI Sets for Location (2011)](https://data.gov.uk/sites/default/files/Designing_URI_Sets_for_Location-V1.0.pdf)

# ¿Quién asigna los URI?

En condiciones ideales, en cada estado miembro debe haber una entidad coordinadora nacional que mantiene prefijos comunes para todos los URI en función del tipo de recurso identificado y que se componen de un dominio y, opcionalmente, de una ruta. Por ejemplo, en España podría ser `http://datos.idee.es/catalogo` para conjuntos de datos y `http://datos.idee.es/recurso` para objetos espaciales. La entidad coordinadora nacional y los proveedores de datos acuerdan los espacios de nombres (`namespace`) apropiados para crear identificadores de recursos y quién es el responsable de garantizar la unicidad de los identificadores locales (`code`, `localId`, etc.). Por ejemplo, se podría acordar entre todos que `http://datos.idee.es/catalogo` es el espacio de nombres que va a ser utilizado para identificar todos los conjuntos de datos de España, mientras que el proveedor de un conjunto de datos concreta podría acordar con la coordinadora que `http://datos.idee.es/recurso/bddl` es el espacio de nombres que va a ser utilizado para identificar todos los objetos espaciales de dicho conjunto. Una vez llegado el acuerdo, el responsable asignado del espacio de nombres, normalmente, el proveedor de datos, será el responsable de mantener los identificadores locales y publicar los datos. 

# ¿Va a existir alguna infraestructura a nivel UE para asignar URI?

No. Tal vez si hay algún conjunto de datos verdaderamente paneuropeo.

# ¿Cuál es el mecanismo a nivel de España?

Por ahora sólo hay una propuesta que está recogida en el documento [Política Común de URI Persistentes para INSPIRE en España (2017)](http://www.idee.es/resources/documentos/PoliticaPID_CODIIGE.PDF). El documento contiene una propuesta de gobernanza y una propuesta técnica, así como una serie de casos de uso donde se muestran las
ventajas de la propuesta. También incluye información de [PID-MS](https://github.com/IAAA-Lab/pid-ms) al ser un ejemplo de implementación de la parte técnica de la propuesta. El documento está en estado borrador por lo que está abierto a comentarios, propuestas, cambios y evolución. 

El documento propone el siguiente patrón para los PID de objetos espaciales:

> `https://datos.idee.es/recurso/{namespace}/{localId}[/{versionId}]`

y el siguiente para conjuntos de datos espaciales:

> `https://datos.idee.es/catalogo/{cdeId}`

Su diseño está fuertemente influenciado por la [Norma Técnica de Interoperabilidad de Reutilización de Recursos de Información](#cómo-nos-afecta-la-norma-técnica-de-interoperabilidad-de-reutilización-de-recursos-de-información) 

# ¿Qué hacer mientras que no exista un mecanismo nacional de asignación de URI?

Todos los espacios de nombres que se van a utilizar hasta que exista el mecanismo nacional de asignación son provisionales. El [artículo 9 del Reglamento 1089/2010](https://eur-lex.europa.eu/legal-content/ES/TXT/HTML/?uri=CELEX:02010R1089-20131230&from=EN) exige en su apartado 2:
> El identificador externo de objeto que identifica de manera única objetos espaciales no se modificará durante el ciclo de vida de un objeto espacial.

Implica en la práctica que el cambio de espacio de nombres, que sería la principal consecuencia del mecanismo nacional, se debe implementar de la siguiente manera:
* Si se utilizan atributos de ciclo de vida:
  * Dar de baja los recursos con el anterior espacio de nombres a una fecha dada (por ejemplo, en objetos espaciales indicándolo con  `endLifespanVersion`).
  * Republicar los recursos cambiando en su identificador el espacio de nombres.
  * Resolver las antiguas URI a los nuevos recursos.
* Si no se utilizan atributos de ciclo de vida:
  * Republicar los recursos cambiando en su identificador el espacio de nombres.
  * Resolver las antiguas URI a los nuevos recursos.

El resultado es que tanto las antiguas como las nuevas URI apuntan a los recursos que usan los nuevos espacios de nombres. En cualquier caso habrá que verificar que las aplicaciones que utilicen estos recursos no se van afectadas. Una solución técnica es incluir en las cabeceras http de respuesta de la resolución de la antigua URI información sobre la equivalencia entre espacios de nombres. 

# ¿Cómo nos afecta la [Norma Técnica de Interoperabilidad de Reutilización de Recursos de Información](https://www.boe.es/boe/dias/2013/03/04/pdfs/BOE-A-2013-2380.pdf)?

Como administraciones públicas esta norma técnica nos da un marco de referencia para identificar con URI información reutilizable. Establece una estructura general de URI:

> http://{base}/{carácter}[/{sector}][/{dominio}][.{ext}][#{concepto}]
>
> http://{base}/{carácter}[/{sector}][/{dominio}][/{concepto}][.{ext}]

Esta estructura puede variar dependiendo de las necesidades o preferencias de una organización pero la parte `base` y `carácter` son invariables. `carácter` es una lista controlada de valores:
* `catalogo`: identifica a documentos y conjuntos de datos información incluidos en el catálogo, incluido el propio catálogo. Un URI que contuviera `/catalogo/` podría ser el identificador de una conjunto de datos.
* `def`: identifica a vocabularios y ontologías. Un URI que contuviera `/def/` podría ser una definición.  
* `kos`: identifica a taxonomías, diccionarios y tesauros. Un URI que contuviera `/kos/` podría ser un término de una lista controlada. 
* `recurso`: identifica un recurso u objeto físico o conceptual. Un URI que contuviera `/recurso/` podría ser un objeto espacial.

Además de la estructura general de la URI establece una política de normalización de las mismas:
* Seleccionar identificadores alfanuméricos cortos únicos, que sean representativos, intuitivos y semánticos.
* Usar siempre minúsculas, salvo en los casos en los que se utilice el nombre de la clase o concepto. Habitualmente, los nombres de las clases se representan con el primer
carácter de cada palabra en mayúsculas.
* Eliminar todos los acentos, diéresis y símbolos de puntuación. Como excepción puede usarse el guión (–).
* Eliminar conjunciones y artículos en los casos de que el concepto a representar contenga más de una palabra.
* Puede usarse el guión (–) como separador entre palabras.
* Evitar en la medida de lo posible la abreviatura de palabras, salvo que la abreviatura sea intuitiva.

Los términos que componen los URI deberán ser legibles e interpretables por el mayor número de personas posible, por lo que se utilizará el castellano o cualquiera de las lenguas oficiales.

# ¿Puedo usar el nombre de una organización en el espacio de nombres?

No. Es una mala práctica. Normalmente genera problemas de mantenimiento ya tanto que el nombre de la organización puede cambiar con el tiempo como puede transferirse a otra organización el mantenimiento de la colección de datos.

# ¿Puedo usar el nombre de una organización en el identificador local?

No. Es una mala práctica. En la mayoría de los casos conocidos la presencia de ese nombre en la URI publicada no se corresponde a un uso real como parte del identificador local en los sistemas de información del publicador.

# ¿Puedo usar identificadores temáticos para implementar los identificadores de objetos espaciales?

Los identificadores temáticos se utilizan como atributos en objetos espaciales y deben publicarse donde estén disponibles, pero dado que describen fenómenos del mundo real, no son adecuados para su uso como un identificador espacial de objetos.

# ¿Los URI llevan metadatos?

Es posible incluir algunos metadatos en el URI o como un enlace al URI (que puede desreferenciarse del URI).

# ¿Puedo versionar URI?

Sí, se puede agregar un mecanismo de control de versiones al URI y se recomienda incluir las reglas en el esquema de URI.

# ¿Puede cambiar la estructura de URI en el futuro?

Es posible pero la persistencia de los identificadores es esencial.Si bien es posible hacer esto, la persistencia de los identificadores es fundamental para la infraestructura y el desarrollo de futuros servicios de información. Los usuarios construirán sus servicios alrededor de estos identificadores y esperan que continúen trabajando.

Dado que las URI en INSPIRE deben ser permanentes, el cambio de estructura de URI implica el mantenimiento en línea de la vieja estructura. Este mantenimiento se puede implementar de tres maneras:
* _Redirección a la nueva URI_. Se responde a la petición redirigiendo al cliente a la URI equivalente en el nuevo esquema.
* _Proxy inverso a la nueva URI_. El servidor que mantiene las viejas URI hace la petición a la URI equivalnte en el nuevo esquema y devuelve la respuesta al cliente.
* _Traducción a la nueva URI_. El servidor que mantiene las viejas URI es el mismo que el que mantiene las nuevas URI interpretando la petición en los términos del nuevo esquema. 

Como cualquier cambio significativo generará costes para los proveedores de datos y los usuarios, por lo que es recomendable diseñar un enfoque sostenible, siempre que sea posible.

# ¿Usar URI significa que no puedo proteger mis datos de descargas no autorizadas?

No. Se pueden utilizar cualquier protocolo y mecanismo de seguridad compatible con el estándar http.

# ¿Qué formato obtengo cuando se resuelve una URI?

Depende de la decisión del productor de datos, mientras el dato siga en línea, y de la entidad coordinadora nacional, en caso de que sepa que el recurso identificado esté dado de baja. Es posible publicar el mismo dato bajo diferentes formatos, dejando que el cliente y el servidor negocien qué formato es el más adecuado utilizando los mecanismos de negociación de contenido que ofrece http. 

# ¿Cómo usarán los usuarios mis datos con URI?

En todo tipo de formas, a menudo usando aplicaciones web. 

# El servicio de descubrimiento INSPIRE está diseñado para localizar conjuntos de datos: ¿cómo encontrará un usuario un objeto espacial discreto utilizando un URI?

Si un usuario ya tiene un URI de un objeto espacial, puede continuar usándolo para hacer referencia al objeto también en otros contextos.

Si un conjunto de datos es proporcionado por un servicio de descarga que admite acceso directo, se puede identificar un objeto espacial de interés específico mediante consultas. Una vez identificado, el URI se puede usar para hacer referencia al objeto espacial.

Para otros conjuntos de datos, es posible que deba descargarse e inspeccionarse todo el conjunto de datos para identificar el URI de un objeto espacial de interés. 

Existe como alternativa el desarrollo nuevos tipos de servicios de descubrimiento que a partir de la información publicada en un servicio de descubrimiento INSPIRE, se descarguen previamente todo los conjuntos de datos y ofrezcan servicios de descubrimiento a nivel de dato. 
