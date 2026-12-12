# Política de privacidad

Vigente desde el 12 de diciembre de 2026. Aplica a los plugins `skills-toolkit` y `security-skills`, publicados por Matías Allende.

## Qué datos recoge el autor

Ninguno. Los plugins son instrucciones en Markdown y scripts que se ejecutan en el equipo de quien los usa. El autor no opera servidores, no recibe copia de lo que se procesa y no incluye telemetría ni analítica.

## Qué ocurre con lo que usted procesa

- Los archivos, el código y los textos que usted entrega a una skill los lee el agente que la ejecuta, ChatGPT o Codex. Su tratamiento lo regulan los términos y la política de privacidad de OpenAI, no este documento.
- `pdf` y `transcribir` convierten documentos y audio en su equipo. `transcribir`, si usted entrega una URL, descarga el audio desde esa dirección con `yt-dlp`.
- `ssllabs` envía a la API de SSL Labs (Qualys) el nombre del dominio que usted pide evaluar y el correo con que usted se registra. Guarda ese correo y la lista de dominios propios en `~/.ssllabs/ssllabs_config.json`, en su equipo. Borrar ese archivo elimina el registro local.
- `herramientas-seguridad` ejecuta escáneres instalados en su equipo. Uno de ellos, `osv-scanner`, consulta osv.dev con nombres y versiones de paquetes, no con el código.

## Cambios y contacto

Cualquier cambio de esta política se publica en este mismo archivo, con su fecha. Las consultas se hacen por la sección Issues del repositorio de cada plugin: https://github.com/matias00allende
