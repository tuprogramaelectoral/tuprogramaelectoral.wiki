# Datos necesarios

Todos los datos que se muestran en la web existen como ficheros dentro del repositorio, de esta forma la administración del contenido se realiza a través de github y su sistema de pull requests.

## Ámbito

Es cada uno de los aspectos en los que dividimos los programas electorales.

### Formato

Ejemplo: `data/ambito/administracion-publica/ambito.json`
```json
{
  "nombre": "Administración Pública"
}
```

Descripción:
 - nombre(*): Nombre del ámbito.

## Partido

Es uno de los partidos que se presenta a las elecciones generales, se ha decidido incluir inicialmente los cuatro partidos con mayor intención de voto aunque no se descarta añadir más cuando los principales programas electorales estén dados de alta.

### Formato

Ejemplo: `data/partido/partido-socialista-obrero-espanol/partido.json`
```json
{
  "nombre": "Partido Socialista Obrero Español",
  "siglas": "PSOE",
  "programa": "http://www.psoe.es/transparencia/informacion-politica-organizativa/programas-electorales/"
}
```

Descripción:
 - nombre(*): nombre del partido.
 - siglas(*): siglas del partido.
 - programa: URL al programa electoral del partido.


## Política

Es un fragmento del programa electoral de un partido reference a un ámbito específico.

### Formato

Ejemplo: `data/ambito/sanidad/politica/ciudadanos/politica.json`
```json
{
  "ambito": "sanidad",
  "partido": "ciudadanos",
  "fuentes": [
    "https://www.ciudadanos-cs.org/nuestras-ideas/sanidad web de ciudadanos"
  ]
}
```

Datos obligatorio:
 - ambito(*): Identificador del ámbito al que pertenece la política.
 - partido(*): Identificador del partido electoral.
 - fuente(*): Descripción de la fuente original de la cual se ha obtenido el texto de la política.

### Contenido

Ejemplo: `data/ambito/energia/politica/podemos/contenido.md`
```markdown
# Plan Nacional de Transición Energética

Crearemos un Plan Nacional de Transición Energética que movilice la inversión...
```

El fichero no puede estar vacío y el formato es [Markdown](https://help.github.com/articles/github-flavored-markdown/).

***
(*): indica que el campo es obligatorio y por lo tanto no puede estar vacío.

Puedes comprobar que los ficheros json son válidos usando este servicio [jslint](http://jsonlint.com/).