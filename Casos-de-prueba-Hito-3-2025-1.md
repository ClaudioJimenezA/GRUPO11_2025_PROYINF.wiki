# Test para HU 3.1
Para testear esta historia de usuario se seleccionó el endpoint funcional **/editor/boletin/{id}/preview/**, en donde cada caso pertenece a distintas clases de equivalencia.

## Test 1: Verifica que se pueda previsualizar un boletín existente luego de haber sido creado/editado desde el editor.
Campo | Valor
-- | --
Endpoint | GET /editor/boletin/{id}/preview/
Método HTTP | GET
Input | ID de boletín válido (creado en setUpClass)
Output definido para test | HTTP 200
Output real | HTTP 200
Contexto | - Boletín creado previamente en setUpClass<br>- Se puede visualizar boletín
Tipo de prueba | Positiva

## Test 2: Verifica el manejo de error al solicitar previsualización de boletín no existente
Campo | Valor
-- | --
Endpoint | GET /editor/boletin/{id}/preview/
Método HTTP | GET
Input | ID de boletín inválido ()
Output definido para test | HTTP 200
Output real | HTTP 404
Contexto | - No existe boletín con ID ()<br>- No se puede visualizar boletín inexistente
Tipo de prueba | Negativa (prueba de error)

<hr>

# Test para HU 5.1
Para testear esta historia de usuario, se seleccionó el endpoint funcional **agregar endpoint**, en donde cada caso pertenece a distintas clases de equivalencia.

## Test 1: Agregar descripción del test 1
Campo | Valor
-- | --
Endpoint | 
Método HTTP | 
Input | 
Output definido para test | 
Output real |
Contexto | 
Tipo de prueba | 

## Test 2: Agregar descripción del test 2
Campo | Valor
-- | --
Endpoint | 
Método HTTP |
Input | 
Output definido para test |
Output real | 
Contexto | 
Tipo de prueba | 
