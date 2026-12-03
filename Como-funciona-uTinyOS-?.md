**# Que es uTinyOS?**

Es un sistema operativo liviano montado arriba de freeRTOS con arquitectura orientada a eventos, con una tarea central que funciona como 
mediador.

**## Como se comunican los modulos?**

Los modulos envian sus mensajes a traves de la cola llamada uM2uT. Envian un struct o registro llamado genericQueueStruct con el siguiente formato:
 - sender
 - reciver
 - event --> Que ocurrio o que orden es
 - config (union) --> sirve para adjuntar datos extra como credenciales del wifi o lo que sea necesario. Ocupa el tamanio del mayor de los   tipo de datos

Cada moudulo en caso de ser necesario, es decir, si espera mensajes del modulo central, crea su cola privada con el formato uT2u<MODULE> (Por ejemplo: uT2uWM --> cola del wifi)

**## Como arranca el sistema?**

app_main: Solo configura los pines del LED RGB, llama a start_uTinyOS() para ceder el control y queda en un bucle mirando flags de estado para hacer titilar los LEDs.

start_uTinyOS(): Inicializa el gestor de tareas (uTask_init), monta el sistema de archivos SPIFFS en Flash, crea la cola global uM2uT, levanta la tarea principal uTinyOS y dispara uModuleManagerStartUp(). uTaskManager hoy funciona como un wrapper seguro sobre xTaskCreatePinnedToCore para chequear memoria al crear tareas.

uModuleManager: Guarda el vector maestro de módulos (uModulesArray[]) y el array global handlers[25]. Cada fila del vector tiene la ficha técnica de la tarea (uTaskConfig_t), el puntero a su cola privada (&uT2u...) y un booleano (initOnStart). Al arrancar, uModuleManagerStartUp() recorre ese vector hasta MODULES y crea solo las tareas que estén en true.

**## Como se coordina el nucleo?**

La tarea central uTinyOS() vive dormida esperando mensajes en uT2uT. Cuando cae uno hace un switch mirando argument.sender  y crea una tara handler descartable (handler_uHTTP, handler_uWIFI).
El handler lee argument->event y traduce lo que le llego en una orden nueva para otro modulo, lo deposita en su cola privada indexando el vector maestro *(uModulesArray[DEST_VECT].module.uTOSQueue)) y se autodestruye con vTaskDelete(NULL).
Ejemplo real HTTP recibe credenciales -> avisa a uTinyOS -> uTinyOS le ordena a Wi-Fi conectarse.