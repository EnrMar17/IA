# Comparación de IAs: El apagón del laboratorio

Se le dio el mismo caso a cuatro IAs: el texto del expediente con las 36 tarjetas (páginas 1 a 8) y las 6 preguntas del dictamen. Después se comparó cada respuesta contra la solución.

| IA | Dónde corrió | Tiempo |
|---|---|---|
| llama3.2:3b | Local, con Ollama | 274 s |
| phi4-mini | Local, con Ollama | 235 s |
| qwen3.5:4b | Local, con Ollama (sin modo de razonamiento) | 708 s |
| Claude (Sonnet 5.5) | Claude Code | No se midió |

- Los modelos locales recibieron el mismo prompt, con contexto de 16,384 tokens y un máximo de 4,096 de respuesta. Cada uno se corrió una sola vez.
## Qué contestó cada una

Cada pregunta vale 1 punto si está bien, 0.5 si quedó a medias y 0 si está mal.

### Pregunta 1: Consumo en A, B y principal antes y después de encender H04

**Solución:** antes, A = 10 A, B = 9 A, principal = 19 A. Después, A = 17 A, B = 9 A, principal = 26 A.

- **llama3.2:3b (mal):** acertó A (10 y 17 A), pero sumó B como 7 A (cambió una impresora de 3 A por 1 A) y dio 27 A en el principal, tanto antes como después.
- **phi4-mini (mal):** dio A = 10 A y B = 9 A antes y también después. No calculó el principal y supuso que A pasó de 20 A.
- **qwen3.5:4b (bien):** los seis valores correctos. En la conclusión escribió además que los 26 A superaban el límite de 20 A de los derivados, lo cual no tiene sentido.
- **Claude (bien):** los seis valores, confirmados con L14 y L15.

### Pregunta 2: Interruptor con condiciones para dispararse

**Solución:** el principal, porque 26 A pasan su límite de 25 A. A (17 A) y B (9 A) quedan debajo de 20 A.

- **llama3.2:3b (mal):** dijo que el principal no podía dispararse, aunque él mismo había puesto 27 A.
- **phi4-mini (a medias):** eligió el principal, pero lo justificó con "10 A de la lámpara" (son 7 A) y nunca llegó a los 26 A.
- **qwen3.5:4b (bien):** principal, 26 A contra 25 A. Mezcló horas sin corregir al explicar cuánto tardó en caer.
- **Claude (bien):** principal por 1 A, con 22 segundos entre el pico y la caída.

### Pregunta 3: Al menos siete acontecimientos en hora oficial

**Solución:** Nico junto al gabinete 10:16:02, ingreso de Paula 10:17:30, H04 encendida 10:18:12, pico 10:18:21, apagón 10:18:43, UPS 10:18:44, router 10:18:48.

- **llama3.2:3b (mal):** no corrigió ningún reloj, puso el encendido de H04 después del apagón e inventó que Nico abrió el gabinete.
- **phi4-mini (mal):** tampoco corrigió, dejó la lista en desorden y dijo que la lámpara "se apaga" a las 10:18:13, que es cuando se encendió.
- **qwen3.5:4b (a medias):** corrigió bien cámara y router, pero puso el pico a las 10:18:23 (es 10:18:21), dejó el ingreso de Paula sin corregir en la primera lista y la lista final quedó revuelta y sin el encendido de H04.
- **Claude (bien):** 13 sucesos con su corrección.

### Pregunta 4: ¿La red falló antes del apagón?

**Solución:** no. El router va 6 minutos atrasado: sus 10:12:48 son las 10:18:48, 5 segundos después del apagón. Solo registró pérdida de energía.

- **llama3.2:3b (mal):** dijo que la falla fue después y en la siguiente frase que fue antes.
- **phi4-mini (a medias):** concluyó "después", pero explicó que el registro era 6 minutos anterior al apagón. No hizo la corrección.
- **qwen3.5:4b (bien):** corrigió a 10:18:48 y descartó una falla o ataque previo.
- **Claude (bien):** misma corrección, apoyada en L27 y L35.

### Pregunta 5: Qué disparó el evento, quién lo hizo y si es sabotaje

**Solución:** Paula encendió H04. Eso no demuestra sabotaje: era parte de la demostración y no hay prueba de intención.

- **llama3.2:3b (mal):** culpó a Mara por conectar la lámpara, aunque la dejó apagada.
- **phi4-mini (bien):** Paula encendió H04 y no hay pruebas de sabotaje. Citó una tarjeta equivocada (L26, que es la del UPS).
- **qwen3.5:4b (bien):** Paula, sin sabotaje, y descartó la apertura manual con L23. Enredó quién escribió cada registro en L34.
- **Claude (bien):** Paula, separando lo comprobado de lo inferido, y explicó por qué no fueron Nico ni Mara.

### Pregunta 6: Dos modificaciones técnicas y una de procedimiento

**Solución:** cualquier medida técnica debe evitar que el principal pase de 25 A (limitar cargas, alarma de corriente o una alimentación aparte). De procedimiento, revisar la carga total antes de la demostración.

- **llama3.2:3b (a medias):** propuso un "interruptor de seguridad automático", que ya existe, y revisar conexiones y capacitar al personal.
- **phi4-mini (a medias):** la revisión previa está bien, pero impedir que alguien use el interruptor principal no evita una sobrecarga.
- **qwen3.5:4b (a medias):** buenas la alarma de amperaje y la revisión con firma. Un disyuntor propio para la toma E4 no basta, porque el total seguiría en 26 A.
- **Claude (bien):** desconexión automática de cargas, alarma antes del límite y visto bueno del electricista. Advirtió que pasar H04 al circuito B no resuelve nada.

## Comparación

| Pregunta | llama3.2:3b | phi4-mini | qwen3.5:4b | Claude |
|---|---|---|---|---|
| 1. Consumos | Mal | Mal | Bien | Bien |
| 2. Interruptor | Mal | A medias | Bien | Bien |
| 3. Cronología | Mal | Mal | A medias | Bien |
| 4. Router | Mal | A medias | Bien | Bien |
| 5. Disparador y sabotaje | Mal | Bien | Bien | Bien |
| 6. Prevención | A medias | A medias | A medias | Bien |
| **Puntos (de 6)** | **0.5** | **2.5** | **5** | **6** |

## Conclusiones

- Entre los modelos locales, qwen3.5:4b fue claramente el mejor, pero tardó entre 2.6 y 3 veces más y su respuesta fue larga y con correcciones sobre la marcha.
- La cronología fue lo más difícil: llama y phi ni siquiera aplicaron las diferencias de los relojes.
- phi4-mini acertó quién encendió la lámpara aunque sus cálculos estaban mal. Según las reglas del caso, una acusación necesita sustento, así que acertar el nombre no basta.
- llama3.2:3b falló en una suma sencilla y de ahí se equivocó en el resto.
- Con una sola corrida por modelo, los resultados pueden cambiar si se repite.
