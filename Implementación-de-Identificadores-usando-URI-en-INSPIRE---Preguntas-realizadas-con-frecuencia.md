# ¿Por qué INSPIRE recomienda usar URI del esquema http para implementar identificadores?

Originalmente, la implementación de INSPIRE no estaba restringida a la Web por lo que se consideraron otros mecanismo de identificación. [Ahora no hay expectativa de que se utilice una red diferente a la Web en INSPIRE](https://inspire.ec.europa.eu/implementation-identifiers-using-uris-inspire-%E2%80%93-frequently-asked-questions/59309). En la Web la información se referencia mediante URI del esquema http. Por lo tanto, para que INSPIRE pueda ser interoperable con otras infraestructuras de información, en particular en el contexto del gobierno electrónico, el uso de URI del esquema http se considera prudente.

No es obligatorio que una http URI se resuelva a una representación del recurso INSPIRE identificado, aunque se considera una buena práctica para algunos recursos INSPIRE como los objetos espaciales.

# ¿Cuáles son los beneficios de las URI?

Se considera que son relativamente fácil de implementar en la potente y altamente escalable infraestructura de la Web. La integración de INSPIRE en la Web favorece la reutilización de datos espaciales de INSPIRE por parte de otras comunidades en la medida que se utilizan tecnologías y protocolos familiares.

El diseño adecuado de esquema URI utilizado para INSPIRE es importante para respaldar su sostenibilidad a lo largo del tiempo. Ejemplos de diseño se pueden encontrar en el [D2.5 Anexo H (informativo) Implementation of Identifiers using URIs in INSPIRE](http://inspire.ec.europa.eu/documents/Data_Specifications/D2.5_v3.4rc3.pdf).

# ¿Cómo se codifican los diferentes identificadores que se utilizan en INSPIRE?

En el formato GML:
* En la propiedad `gml:identifier` de cada objeto espacial o conjunto de datos como una URI.
* Como atributos `inspireId` del objeto espacial usando el tipo de datos `base:identifier`.
* Si es un identificador temático (identificador de un fenómeno del mundo real) se codifican como atributos del objeto espacial usando el tipo de datos `base2:ThematicIdentifiers`

Está en discusión si se mantiene o se descarta la propiedad `inspireId` en el formato GML.

En otros formatos, la codificación de los identificadores tendrá que ser especificada caso por caso dependiendo de las características del formato.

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
¿Quién asigna los URI?

Una vez que un dominio ha sido registrado a nivel nacional (o por una organización internacional), idealmente por el cuerpo coordinador y los espacios de nombres apropiados acordados, el proveedor de datos puede continuar asignando el URI y publicar sus datos.

¿Inspire va a organizar un marco de URI?

No, el marco existe porque INSPIRE está reutilizando los recursos web existentes. Idealmente, cada estado miembro (y tal vez la UE para cualquier conjunto de datos verdaderamente paneuropeo), establecerá su propio dominio y gestionará sus propios recursos. Esto reducirá los costos y garantizará que los estados miembros no estén limitados por los recursos de terceros.

No tenemos mecanismos de URI definidos a nivel nacional en mi estado miembro: ¿cómo empiezo?

Acérquese a su organismo coordinador nacional en primera instancia. También observe lo que otros Estados miembros han estado haciendo y aproveche las oportunidades para debatir esto en los grupos paneuropeos de INSPIRE.

¿Puedo usar identificadores temáticos para objetos espaciales?

Los identificadores temáticos se utilizan como atributos en objetos espaciales y deben publicarse donde estén disponibles, pero dado que describen fenómenos del mundo real, no son adecuados para su uso como un identificador espacial de objetos.

¿Los URI llevan metadatos?

Es posible incluir algunos metadatos en el URI o como un enlace al URI (que puede desreferenciarse del URI).

¿Puedo versionar URI?

Sí, se puede agregar un mecanismo de control de versiones al URI y se recomienda incluir las reglas en el esquema de URI.

¿Puedo cambiar la estructura de URI unos años si lo necesito?

Si bien es posible hacer esto, la persistencia de los identificadores es fundamental para la infraestructura y el desarrollo de futuros servicios de información. Los usuarios construirán sus servicios alrededor de estos identificadores y esperan que continúen trabajando.

Los URI se pueden "redireccionar" cuando se desreferencia y una forma de desacoplar el esquema de URI de los detalles de implementación es usar esta capacidad estándar de HTTP. Sin embargo, como la redirección tiene un impacto en el rendimiento, la redirección se debe usar con cuidado.

Como cualquier cambio significativo generará costos para los proveedores de datos y los usuarios, se recomienda diseñar un enfoque simple y mantenerlo en el futuro, siempre que sea posible.

¿Usar URI significa que no puedo proteger mis datos de descargas no autorizadas?

Aún puede proteger sus datos utilizando mecanismos de seguridad web estándar, aunque eso limitará claramente los beneficios más amplios de la publicación para respaldar la reutilización.

¿Qué obtengo cuando sigo un URI?

Esto depende de qué y cómo el editor de datos ha configurado sus datos. Es posible publicar datos en varios formatos, p. HTML, GML, JSON, RDF, Shapefiles, GeoTIFF, etc. HTTP admite la negociación de contenido entre el cliente y el servidor. La mayoría de los proveedores de datos probablemente comiencen por satisfacer el requisito mínimo y lo extiendan a lo largo del tiempo en función de la demanda.

¿Cómo usarán los usuarios mis datos con URI?

En todo tipo de formas, a menudo usando aplicaciones y API web ya que el URI es principalmente "legible por máquina". Esto refuerza la necesidad de mantener un enfoque consistente y simple en la publicación de datos.

El servicio de descubrimiento INSPIRE está diseñado para ubicar conjuntos de datos: ¿cómo encontrará un usuario un objeto espacial discreto utilizando un URI?

Si un usuario ya tiene un URI de un objeto espacial, puede continuar usándolo para hacer referencia al objeto también en otros contextos.

Si un conjunto de datos es proporcionado por un servicio de descarga que admite acceso directo, se puede identificar un objeto espacial de interés específico mediante consultas, p. usando la ubicación, identificadores temáticos u otras propiedades. Una vez identificado, el URI se puede usar para hacer referencia al objeto espacial.

Para otros conjuntos de datos, es posible que deba descargarse e inspeccionarse todo el conjunto de datos para identificar el URI de un objeto espacial de interés.

