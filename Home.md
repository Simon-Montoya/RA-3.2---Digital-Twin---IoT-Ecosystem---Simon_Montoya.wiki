# Gemelo digital para el control de nivel de un tanque

**Actividad:** RA2.3 – Gemelo digital de automatización del control de nivel de tanque     

## 1. ¿En qué consistió el proyecto?

En la actividad anterior ya teníamos la lógica de un tanque de agua desarrollada en Ladder, una pantalla de visualización en CODESYS (HMI) y un montaje con Arduino UNO, interruptores DIP y LED. Para esta entrega, el objetivo fue conectar esas partes y hacer que el estado del tanque pudiera consultarse y modificarse también desde el propio HMI y la plataforma de Ubidots.

El tanque es una representación del nivel de agua, no un recipiente con medición de agua real. Usamos 5 interruptores para simular los sensores de nivel vacio, bajo, medio, alto Error. Según la combinación de entradas, el programa identifica si el tanque está vacío, bajo, en nivel ideal, alto o si existe una combinación de sensores incorrecta.

Al finalizar logramos usar tres formas de control: desde los interruptores de la protoboard, desde los botones de la HMI y desde un panel en Ubidots. En las pruebas realizadas, los cambios se reflejaron en la pantalla de CODESYS y en los LED físicos.

<img width="900" height="1600" alt="01_Montaje_Arduino_Protoboard" src="https://github.com/user-attachments/assets/634b3692-e7e8-4fc2-9cdb-a72754e453a5" />

**[Figura 1. Fotografía del montaje con Arduino UNO, DIP switches y los cinco LED.]**


La decisión más importante fue conservar el Arduino UNO que ya tenía. Como esta placa no cuenta con WiFi integrado, usamos la conexión USB para comunicarnos con CODESYS mediante Modbus RTU. Así se pudo aprovechar el montaje físico sin comprar otro microcontrolador.

Para conectar el PLC con Internet, utilizamos un programa de Python en el mismo computador. Python consulta CODESYS por Modbus TCP y se comunica con Ubidots a través de su API HTTPS.

```mermaid
flowchart TD
    U[Ubidots: Switch, Slider y monitoreo] <-->|HTTPS API| P[Python: gemelo_digital.py]
    P <-->|Modbus TCP, puerto 1502| C[CODESYS Control Win: Ladder y HMI]
    C <-->|Modbus RTU por USB| A[Arduino UNO]
    A --- F[DIP switches y LED de protoboard]
```

Esta organización tiene una ventaja: Python no necesita abrir el puerto serial del Arduino. CODESYS mantiene la conexión RTU y Python se comunica con él por TCP. De esta manera evitamos que dos programas intenten utilizar el mismo puerto COM al mismo tiempo.

### Parámetros de comunicación utilizados

| Comunicación | Configuración |
|---|---|
| Arduino–CODESYS | Modbus RTU mediante USB, 9600 baudios, 8 bits, sin paridad y 1 bit de parada |
| Identificador Arduino | Servidor Modbus ID 1 |
| Puerto de Windows | COM4 en la última prueba; puede cambiar al reconectar la placa |
| Python–CODESYS | Modbus TCP en `127.0.0.1:1502` |
| Python–Ubidots | API HTTPS con token de autenticación |

## 3. Montaje físico y señales

El Arduino lee tres entradas digitales que provienen de los interruptores DIP. Cuando un interruptor se activa, la entrada recibe 5 V. El montaje utiliza resistencias pull-down para que las entradas tengan un valor definido cuando el interruptor está apagado.

Los LED indican el estado calculado por CODESYS. Arduino no decide el nivel del tanque: recibe las órdenes enviadas por el PLC y enciende las salidas correspondientes.

| Señal | Pin de Arduino | Función |
|---|---|---|
| B1 | D2 | Sensor de nivel bajo |
| B2 | D3 | Sensor de nivel medio |
| B3 | D5 | Sensor de nivel alto |
| H1 | D9 | Nivel ideal |
| H2 | D11 | Nivel bajo |
| H3 | D7 | Nivel alto |
| H4 | D13 | Tanque vacío |
| H5 | D12 | Error de sensores |

## 4. Lógica del tanque en CODESYS

La lógica original se mantuvo en `PLC_PRG`, utilizando Ladder. Los sensores B1, B2 y B3 se interpretan de abajo hacia arriba: un sensor superior no debería estar activo si los sensores inferiores están apagados. Por eso el programa también incluye una salida para errores de sensores.

| B1 | B2 | B3 | Estado | Salida |
|---|---|---|---|---|
| 0 | 0 | 0 | Vacío | H4 |
| 1 | 0 | 0 | Bajo | H2 |
| 1 | 1 | 0 | Ideal | H1 |
| 1 | 1 | 1 | Alto | H3 |
| 0 | 1 | 0 | Error | H5 |
| 0 | 0 | 1 | Error | H5 |
| 0 | 1 | 1 | Error | H5 |
| 1 | 0 | 1 | Error | H5 |

La HMI muestra el tanque, los indicadores de estado y los controles que permiten simular los sensores. Al integrar el Arduino surgió un inconveniente: las entradas físicas sobrescribían los valores de los botones de la HMI en cada ciclo. Para resolverlo agregamos un selector de modo, de manera que el PLC sepa de dónde debe tomar las señales.

Más adelante ampliamos ese selector para aceptar un tercer modo, correspondiente a Ubidots. La lógica original para determinar los estados no necesitó cambiarse.

<img width="630" height="872" alt="02_HMI_Tanque" src="https://github.com/user-attachments/assets/33485941-5869-4ee1-9f0b-365f4008e749" />
<img width="1067" height="493" alt="03_Ladder_Estados" src="https://github.com/user-attachments/assets/316ed78d-14e7-490f-ba42-b4f5469619a8" />



### Los tres modos de operación

**Modo físico.** Los DIP switches envían las señales al Arduino y, mediante Modbus RTU, CODESYS recibe B1, B2 y B3. El resultado aparece en la HMI y en los LED.

**Modo virtual.** Los botones de la HMI generan las entradas. CODESYS calcula el estado y envía las salidas a Arduino para que se enciendan los LED.

**Modo IoT.** Un Switch de Ubidots habilita el control remoto y un Slider permite elegir el nivel entre 0 y 3. Python lee el comando, lo escribe en CODESYS y el PLC lo convierte en las tres señales que necesita el Ladder. El resultado se refleja en la HMI y la protoboard.

## 5. Mapeo de datos

### Modbus RTU: entre Arduino y CODESYS

| Tipo de dato | Dirección inicial (base 0) | Variables | Función |
|---|---:|---|---|
| Discrete Inputs | 0 | B1, B2 y B3 (bits 0–2) | FC02 |
| Coils | 0 | H1 a H5 (bits 0–4) | FC15 |

<img width="1181" height="178" alt="05_Modbus_RTU_Mapping" src="https://github.com/user-attachments/assets/96ac0cea-f9cf-457e-b9b1-a356eb92b05d" />


### Modbus TCP: entre Python y CODESYS

| Tipo de registro | Dirección (base 0) | Variable de `GVL_IoT` | Dirección de datos |
|---|---:|---|---|
| Input Register | 0 | `NivelIoT` | CODESYS → Python |
| Input Register | 1 | `SensoresIoT` | CODESYS → Python |
| Holding Register | 0 | `ModoControlIoT` | Python → CODESYS |
| Holding Register | 1 | `NivelRemotoIoT` | Python → CODESYS |

Para simplificar la lectura, CODESYS concentra los tres sensores en un registro. B1 utiliza el primer bit, B2 el segundo y B3 el tercero. Así, cuando B1 y B2 están encendidos y B3 apagado, `SensoresIoT` tiene valor **3**.

Se utilizan tres programas en la tarea principal, en este orden:

1. `IoT_Commands`: interpreta la orden remota, cuando está habilitada.
2. `PLC_PRG`: ejecuta el Ladder y determina las salidas.
3. `IoT_Publish`: prepara el nivel y el estado de los sensores para que los lea Python.
<img width="952" height="175" alt="06_Codesys_Python_Lectura" src="https://github.com/user-attachments/assets/15754808-fa34-4789-b7d2-48190afc9df5" />


## 6. Integración con Ubidots

Creamos un dispositivo llamado `tanque-digital` con seis variables. Cuatro se usan para mostrar información y dos para enviar comandos.

| Variable en Ubidots | Uso | Valores |
|---|---|---|
| `nivel_tanque` | Estado actual | 0 vacío, 1 bajo, 2 ideal, 3 alto, 4 error |
| `sensor_bajo` | Monitoreo de B1 | 0 o 1 |
| `sensor_medio` | Monitoreo de B2 | 0 o 1 |
| `sensor_alto` | Monitoreo de B3 | 0 o 1 |
| `modo_control` | Switch de control IoT | 0 local, 1 IoT |
| `nivel_remoto` | Slider de nivel | 0 a 3 |

Primero verificamos que Python pudiera leer un registro de prueba de CODESYS con valor **1234**. Después lo reemplazamos por los registros reales de nivel y sensores. Más adelante construimos un programa que publica los cambios automáticamente en Ubidots.

Para el control remoto utilizamos los Holding Registers. Primero comprobamos la escritura desde Python y después conectamos el Switch y el Slider del dashboard. Hubo un problema con las consultas de las dos variables de control: aunque los valores cambiaban en Ubidots, las rutas utilizadas devolvían **HTTP 404**. Finalmente consultamos esas variables por sus identificadores de la API y conseguimos que el panel controlara la HMI y los LED.

<img width="1916" height="1070" alt="07_Dashboard_Ubidots" src="https://github.com/user-attachments/assets/54a08b68-f3e7-40f9-a601-7fb9639455e2" />

## 7. Pruebas realizadas

En lugar de quedarnos solamente con una captura de comunicación, probamos los cambios desde las tres fuentes de control.

| Prueba | Qué se hizo | Resultado |
|---|---|---|
| Lectura física | Activar B1 en la protoboard | La variable correspondiente cambió en CODESYS |
| Nivel ideal | Activar B1 y B2 | La HMI y los LED mostraron nivel ideal |
| Control desde HMI | Cambiar sensores desde los botones virtuales | Se actualizaron la HMI y los LED físicos |
| Lectura TCP | Leer `PruebaTCP = 1234` desde Python | Se recibió 1234 correctamente |
| Lectura real | Consultar nivel y sensores desde Python | Se recibió nivel ideal con B1 y B2 activos |
| Publicación IoT | Mover DIP switches con el monitor Python en ejecución | Se actualizaron las variables en Ubidots |
| Control remoto | Cambiar el Slider de Ubidots con Switch en ON | Cambiaron la HMI y los LED de la protoboard |
| Retorno local | Desconectar el puente de Ubidots según la prueba realizada | Se observó regreso al modo local |

<img width="1452" height="816" alt="08_Ubidots_Nivel_Remoto" src="https://github.com/user-attachments/assets/6533f7d3-e4cf-46ae-9b19-d03a492dc04f" />
<img width="1420" height="841" alt="09_Ubidots_Modo_Control" src="https://github.com/user-attachments/assets/e864d8c7-80d2-4615-8190-7c23368de5cb" />



Esta parte es importante porque muestra el proceso real de implementación y las decisiones tomadas para poner a funcionar todo el sistema.

## 8. Alcance y limitaciones

El montaje funciona como prototipo de control y visualización, pero utiliza sensores simulados y LED. No hay medición continua de volumen, bomba física ni actuadores hidráulicos. Además, el computador debe permanecer encendido para ejecutar CODESYS y el puente Python; Arduino UNO no se conecta directamente a Internet.


## 9. Conclusiones

Se conisguio conectar el montaje físico, la lógica del PLC, la HMI y una plataforma IoT sin reemplazar el Arduino UNO. Modbus RTU permitió comunicar el Arduino con CODESYS, mientras que Python sirvió de puente mediante Modbus TCP y la API de Ubidots.

La parte más útil del proyecto fue comprobar que los tres modos realmente operan sobre el mismo sistema: cambiar un DIP switch, presionar un botón de la HMI o enviar una orden desde Ubidots termina actualizando el estado del tanque y los LED físicos. También logramos conservar la detección de errores definida en el Ladder inicial.

Como mejoras futuras podríamos usar sensores de nivel reales, incorporar un actuador como una bomba y agregar una supervisión autónoma de pérdida de comunicación dentro del PLC. Para esta actividad dejamos implementado y probado el prototipo solicitado.

