# Casos de prueba

Se implementaron una serie de casos de pruebas para testear las dos HU funcionales que hay actualmente en nuestro proyecto, la HU 3.1 y la HU 5.1

## Test 1: Se puede acceder a editar un boletín existente creado recientemente.
Campo | Valor
-- | --
Endpoint | /editor/boletin/{id}/editar/
Método HTTP | GET
Input |  ID de boletín válido (Creado con SetUpClass)
Output esperado | Código 200 (éxito)
Contexto | -Se intenta acceder a editar un boletín existente
Tipo de prueba | Positiva

## Test 2: No se puede acceder a editar un boletín inexistente
Campo | Valor
-- | --
Endpoint | /editor/boletin/-1/editar/
Método HTTP | GET
Input | Credenciales de usuario editor (username/password)
Output esperado | Código 404 (fallo)
Contexto | -No existe boletín con ID -1<br>- Se intenta acceder a editar un boletín que no existe
Tipo de prueba | Positiva (verificación de permisos)

## Test 3: Editor puede acceder a vista de edición
Campo | Valor
-- | --
Endpoint | /editor/
Método HTTP | GET
Input | Credenciales de usuario editor (username/password)
Output esperado | Código 200 (éxito) o 302 (redirección)
Contexto | - Usuario con rol editor autenticado intenta acceder a la vista de editor
Tipo de prueba | Positiva (verificación de permisos)

## Test 4: Lector no puede acceder a vista de edición
Campo | Valor
-- | --
Endpoint | /editor/
Método HTTP | GET
Input | Credenciales de usuario lector (username/password)
Output esperado | Código 403 (prohibido)
Contexto | - Usuario con rol lector autenticado intenta acceder a vista de editor
Tipo de prueba | Negativa (control de accesos)

## Test 5: Editor puede ver PDFs
Campo | Valor
-- | --
Endpoint | /pdfs/
Método HTTP | GET
Input | Credenciales de usuario editor (username/password)
Output esperado | Código 200 (éxito) o 302 (redirección)
Contexto | - Usuario editor intenta acceder PDFs
Tipo de prueba | Positiva 

## Test 6: Lector puede ver PDFs
Campo | Valor
-- | --
Endpoint | /pdfs/
Método HTTP | GET
Input | Credenciales de usuario lector (username/password)
Output esperado | Código 200 (éxito) o 302 (redirección)
Contexto | Usuario lector intenta acceder PDFs
Tipo de prueba | Positiva 

## Test 7: Editor no debería fallar al acceder a PDFs
Campo | Valor
-- | --
Endpoint | /pdfs/
Método HTTP | GET
Input | Credenciales de usuario editor (username/password)
Output esperado | Código 200 (éxito) o 302 (redirección)
Contexto |- Verificación que usuario editor puede acceder consistentemente a PDFs
Tipo de prueba | Positiva (prueba inversa de consistencia)

## Test 8: Lector no debería poder editar boletines
Campo | Valor
-- | --
Endpoint | /editor/boletin/1/editar/
Método HTTP | POST
Input | Credenciales lector + datos de edición (titulo, contenido, acción)
Output esperado | Código 403 (prohibido)
Contexto |- Verificar que lectores no puedan realizar operaciones de edición
Tipo de prueba | Negativa (prueba inversa de seguridad)