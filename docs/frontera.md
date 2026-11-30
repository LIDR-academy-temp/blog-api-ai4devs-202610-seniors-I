Dupliqué la regla alwaysApply `.cursor/rules/metadatos-simbolos.mdc` en blog-api y en blog-ai para que el agente cargue los seis campos de metadatos desde cualquiera de las dos raíces git.

Dejaría de cumplirse en el instante en que la sesión se abre solo desde el repositorio que no tiene ese `.mdc` (la frontera es el workspace root de Cursor); lo comprobé abriendo el archivo tocado y mirando si encima de la función o clase nueva faltaba el bloque Autor / fechas / pre / post.
