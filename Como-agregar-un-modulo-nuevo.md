En este texto se explicara lo minimo e indispensable a la hora de desarollar un modulo nuevo, es decir, los pasos previos antes de ponerte a escribir la funcionalidad en tu archivo principal del modulo. Para la explicacion, se tomara de ejemplo al modulo OTA (over the air).

## Declarar el contrato en uEvents.h

- Para comenzar se declara el identificador del modulo para que el sistema reconozca que existe, sumando el modulo al enum uModulesDefined (Por ejemplo: uOTA).
- Luego se definen los estados y ordenees en uEventsType respetando la convencion uMODULO_ACCION (como minimo el evento de arranque uOTA_START, mas lo que se use despues).
- Por ultimo se declara en caso de ser necesario los datos extra que utilice el modulo, agregando un campo dentro de la union config.

## Actualizar indices y limites en uModuleManager.h

Hay que habilitarle su lugar en los arrays internos del gestor.

- Primero se debe agregar uOTA_VECT a continucacion del ultimo indice apra que tenga su propia posicion reservada en handlers[25]
- Luego se debe incrementar en 1 la constante MODULES para que el bucle for de uModuleManagarStartUp() no corte antes de llegar a la fila nueva y el modulo nunca arranque.

## Registrar el modulo en uModuleManager.c y su CMakeList.txt

Aca el SO se entera de como y cuando tiene que lanzar tu modulo al encenderse.

- Se debe incluir el modulo arriba "#inclyde uOTAManager.h" y realizar el respectivo define "#Define uOTA_STARTUP true"
- Agregar una fila en uModulesArray[], colocando un elemento nuevo con la estructura uTaskConfig_t (nombre, identificador uOTA (mismo nombre que en uModulesDefined de uEvents.h), función de arranque uOTA_init, &handlers[uOTA_VECT], parámetros iniciales en NULL, stack chico de 2048, prioridad 24, afinidad de core y el puntero a su buzón privado &uT2uOTA), seguido del booleano uOTA_STARTUP.
- POr ultimo sa debe abrir components/uModuleManager/CMakeLists.txt y sumar el nombre de tu carpeta (uOTAManager) dentro de REQUIRES, si no el compilador no encuentra el #include.

## Armar la cascara del componente (components/uOTAManager/)

Necesita tres archivos minimos para compilar y enlazarse al sistema

- El primero es CMakeList.txt donde se registra el .c en SRCS, la carpeta include en INLCUDE_DIRS y listar en REQUIRES los componentes que usa (freeRTOS, el componente donde vivien uEvents.h y uTaskManager.h) y los drives de ESP-IDF que necesite).
- El segundo es exponer en include/uOTAManager.h únicamente lo que necesita ver uModuleManager.c: la declaración extern de la cola privada (extern QueueHandle_t uT2uOTA;) y el prototipo void uOTA_init(void *pvParameters);
- A partir de aca ya se puede comenzara escibir el codigo en el modulo, en este caso que fue tomado de ejemplo, en uOTAManager.c.

## Enganchar reacciones en uTinyOS.c

En caso de ser necesario, generalmente lo es, tenes que agregar en uTinyOS() case uOTA en el switch (argument.sender) y crear su tarea descartable handler_uOTA que en base al evento decide que hacer.