# Bienvenido a la wiki de CACIC 2018!

Aqui se encuentran documentados el  contexto, sistema, modelos de datos asi como la API del trabajo especial entregable **CACIC 2018** creados por los alumnos de [TUDAI](https://www.exa.unicen.edu.ar/es/estudios/carreras-pregrado/tudai):

* Martino Martinez Fabián
* Muñoz Silvina
* Vázquez Rodrigo

Para la materia [Arquitecturas web](http://tudai2-2.alumnos.exa.unicen.edu.ar/arq-web)

## Contexto

**CACIC 2018** es una aplicación para manejar el _congreso CACIC 2018_ que se llevó a cabo en la sede de Tandil de la UNICEN durante el mes de Octubre del año 2018. La aplicación permite determinar:

* Qué evaluadores pueden asignarse a un determinado trabajo
* Qué trabajos pueden asignarse un evaluador particular
* Cuántos trabajos tiene un evaluador determinado 
* Determinar si un evaluador dado es general o experto

El sistema puede tener dos tipos de usuarios: autor y evaluador (roles). Cada usuario puede ser autor y/o evaluador, pero no podrá evaluar artículos de su autoría ni de colegas del mismo lugar de trabajo. Cada artículo debe ser asignado a 3 revisores (evaluadores) y cada revisor puede revisar hasta 3 artículos.
