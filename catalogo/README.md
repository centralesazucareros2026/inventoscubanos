# Marcas históricas — proyecto Inventos Cubanos

Propuesta para ampliar https://inventoscubanos.cubanosexitosos.com/ sin sustituir su contenido actual. Colección editorial independiente de las patentes, con enlaces a fuentes primarias.

## Archivos
- INDICE.md: navegación por categorías.
- fichas/: 127 documentos Markdown individuales con YAML.
- datos.json: datos estructurados para construir un catálogo y buscador.
- PLAN_EDITORIAL.md: estrategia de publicaciones.
- CONTROL.md: exclusiones y coincidencias de ID.

## Integración sugerida
1. Crear una sección «Marcas históricas» en la navegación existente.
2. Revisar las fichas individualmente antes de publicar. El campo published: false evita tratarlas como textos definitivos; adaptar al generador real.
3. Descargar las imágenes originales de las fichas verificadas cuando los derechos lo permitan, guardarlas localmente y anotar su procedencia.
4. Usar los enlaces del índice como navegación estática, o construir una búsqueda con datos.json.
5. Completar resultados 51–150 de la búsqueda histórica, sin duplicar IDs.

No se ha modificado el sitio en producción. El paquete es independiente de tecnologías como Jekyll o Hugo; sus rutas de publicación e imágenes deben adaptarse al repositorio real. No se han incluido imágenes ni se han inventado ubicaciones o números de registro.
