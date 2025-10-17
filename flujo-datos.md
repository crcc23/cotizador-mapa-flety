Análisis del Flujo de Datos en Endpoints de Flety
Este documento detalla el flujo de datos para dos endpoints clave utilizados en la aplicación
web de Flety: https://flety.io/w_typelist y https://flety.io/web_fareestimate. El análisis se basa
en los archivos de código fuente proporcionados, principalmente HeroSection.vue y el store
de Vuex en index.js.
1. Endpoint: https://flety.io/w_typelist
Este servicio es fundamental para inicializar el formulario de cotización de fletes.
Propósito
El propósito de este endpoint es obtener todos los datos necesarios para poblar los menús
desplegables (selects) del formulario de cotización. Esto incluye los modelos de camión,
tipos, capacidades y servicios disponibles que el usuario puede seleccionar.
Invocación (¿Cuándo se llama?)
● La llamada a este endpoint se realiza una sola vez cuando el componente principal
de la página de inicio (HeroSection.vue) se carga.
● Específicamente, el ciclo de vida mounted() del componente llama al método
getData(), el cual a su vez dispara la acción de Vuex getDropDownData.
● Esta acción en el store (store/index.js) es la que ejecuta la petición axios.get al
endpoint https://flety.io/w_typelist.
Datos Enviados
● Al ser una petición GET, no se envía ningún cuerpo de datos (payload). La
solicitud se hace directamente a la URL para obtener la configuración inicial del
formulario.
Datos Recibidos y su Uso
● El endpoint responde con un objeto JSON que contiene toda la jerarquía de opciones
para los fletes. Por ejemplo, el objeto citytypes contiene los modelos de camión, y
cada modelo a su vez contiene sus tipos, capacidades y servicios asociados.
● Una vez recibidos, los datos se guardan en el estado global de la aplicación usando
una "mutación" de Vuex llamada setAllUsers.
● El componente HeroSection.vue accede a estos datos a través de "getters" de Vuex
(como allUsers) y los utiliza para renderizar las opciones en los siguientes campos del
formulario:
○ MODELO DE CAMION
○ TIPO DE CAMION
○ CAPACIDAD
○ TIPO DE SERVICIO
En resumen, w_typelist carga la "inteligencia" del formulario, asegurando que los
usuarios solo puedan seleccionar combinaciones válidas de vehículos y servicios.
2. Endpoint: https://flety.io/web_fareestimate
Este servicio es el núcleo del cotizador, ya que calcula el costo estimado del flete basándose
en la selección del usuario.
Propósito
El propósito de este endpoint es calcular y devolver una cotización estimada del flete.
Toma como entrada todos los parámetros seleccionados por el usuario en el formulario, junto
con el origen y el destino.
Invocación (¿Cuándo se llama?)
● La llamada se activa cuando el usuario hace clic en el botón "COTIZA TU
FLETE".
● Este botón invoca al método Cotizar dentro del componente HeroSection.vue, el cual
ejecuta la petición axios.post al endpoint https://flety.io/web_fareestimate.
Datos Enviados
Se envía un objeto JSON (payload) con la siguiente estructura y origen de datos. Estos datos
se ensamblan en la propiedad computada fareData:
Datos Recibidos y su Uso
● El endpoint responde con un objeto JSON que contiene los detalles de la cotización.
Los campos clave son:
○ estimated_fare: El costo estimado del flete.
○ time: El tiempo aproximado del viaje en minutos.
○ cancellation_fees: La tarifa por cancelación.
● Estos datos se almacenan en la variable cotizacion del componente.
● Finalmente, se muestra un diálogo (popup) al usuario con un resumen de la
cotización, presentando el costo, el tiempo estimado y la tarifa de cancelación.
En resumen, web_fareestimate toma la selección completa del usuario, la procesa y
devuelve el resultado final de la cotización.
Campo Valor de Ejemplo Origen del Dato
service_type_id "60f..."
El _id del objeto seleccionado en el campo MODELO DE
CAMION.
selected_model_id "610..." El _id del objeto seleccionado en el campo TIPO DE CAMION.
selected_service_id "611..."
El _id del objeto seleccionado en el campo TIPO DE
SERVICIO.
selected_capacity_id "612..." El _id del objeto seleccionado en el campo CAPACIDAD.
number_of_helpers 2 El número seleccionado en el campo NO DE CALETEROS.
pickup_latitude 10.4806
La latitud obtenida del autocompletado de Google Maps para el
campo ORIGEN.
pickup_longitude -669.036
La longitud obtenida del autocompletado de Google Maps para
el campo ORIGEN.
destination_latitude 10.2452
La latitud obtenida del autocompletado de Google Maps para el
campo DESTINO.
destination_longitud -675.958
La longitud obtenida del autocompletado de Google Maps para
el campo DESTINO.
distance 85.5
Calculado dinámicamente en el frontend usando la función
getDistanceFromLatLonInKm con las coordenadas de origen y
destino.
Otros campos 0, 1, etc.
Valores fijos (hardcodeados) en el objeto fareData como
is_multiple_stop, surge_multiplier, etc..