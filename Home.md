# MasterMind Multijugador (Python)

Juego sencillo tipo MasterMind para dos jugadores usando sockets TCP (cliente/servidor) en Python. Un jugador fija (o deja que se genere) una combinación secreta de 4 colores y el otro intenta adivinarla. Luego se intercambian roles y se comparan resultados.

## Índice
1. Características
2. Requisitos e instalación
3. Cómo ejecutar
4. Cómo jugar (flujo rápido)
5. Colores y reglas
6. Protocolo (resumen)
7. Estructura del código
8. Ejemplo rápido de sesión
9. Solución de problemas (rápido)
10. Mejoras futuras (ideas)
11. Licencia

---

### 1. Características
- Python 100% estándar (sin dependencias externas).
- Cliente y servidor separados.
- Servidor multihilo: un hilo por cliente.
- Mini-protocolo textual con separador `#`.
- Cálculo de aciertos (exactos) y semiaciertos (color correcto en lugar incorrecto).
- Turnos configurables.
- Alternancia de roles para que ambos intenten adivinar.

### 2. Requisitos e instalación
```bash
git clone https://github.com/tu-usuario/tu-repo.git
cd tu-repo
python3 --version   # Recomendado 3.8+
```
(Usa la URL real de tu repositorio.)

Opcional entorno virtual:
```bash
python3 -m venv venv
source venv/bin/activate   # Linux/macOS
# o en Windows:
# venv\Scripts\activate.bat
```

### 3. Cómo ejecutar
Servidor (ejemplo puerto 5000):
```bash
python3 TCPservidorP3.py -i 0.0.0.0 -p 5000
```
Clientes (en dos terminales):
```bash
python3 TCPclienteP3.py -n Jugador1 -i 127.0.0.1 -p 5000
python3 TCPclienteP3.py -n Jugador2 -i 127.0.0.1 -p 5000
```

### 4. Cómo jugar (flujo rápido)
1. Jugador1: elige C (crear).
2. Jugador2: elige U (unirse) y selecciona el ID de partida mostrado.
3. Jugador que creó: define número máximo de turnos (ej. 8).
4. Uno define combinación secreta (o escribe `nocombiCode` para que se genere).
5. El otro prueba combinaciones (4 letras).
6. Se muestran aciertos, semiaciertos y número de turno.
7. Cambian roles automáticamente.
8. Se muestran resultados (ganador / empate / sin ganador).
9. Opción de volver a jugar (S / N).

### 5. Colores y reglas
- Longitud fija: 4 símbolos.
- Símbolos válidos: `r g y b k w`
  - r = rojo, g = verde, y = amarillo, b = azul, k = negro, w = blanco.
- Acierto: color y posición correctos.
- Semiacierto: color existe pero en otra posición.
- Entrada inválida o longitud incorrecta → no cuenta turno.
- `nocombiCode` → genera combinación aleatoria.

### 6. Protocolo (resumen)
Mensajes con formato: `ETIQUETA#dato1#dato2...`
Principales etiquetas cliente → servidor:
- `INFO#ip#puerto#nombre`
- `HELLO#...` (menú / reinicio)
- `CREAR#...`
- `UNION#...`
- `IDPARTIDA#n`
- `TURNOS#n`
- `COMBINACION#rgby` (o `nocombiCode`)
- `JUGAR#rgby`
- `NEWGAME#...` (cambio de roles)
- `OVER#...` (pedir resultados)
- `SALIR#...`

Respuestas comunes (prefijos):
- `TIPO: Turno#...`
- `TIPO: Ganador#...`
- `TIPO: Fin de la partida#...`
- `TIPO: Error#...`

### 7. Estructura del código
Archivos principales:
- `TCPservidorP3.py`: inicia servidor y acepta clientes.
- `socketHiloP3.py`: hilo por cliente, interpreta mensajes.
- `MasterMindP3.py`: lógica del juego (colores, conteo).
- `TCPclienteP3.py`: interfaz por consola del jugador.
- `newSocket.py`: envoltura de socket con prefijo de longitud.
- `argumentosServidorP3.py` / `argumentoClienteP3.py`: parseo de argumentos.
- `listaEnlazada.py`: estructura simple para guardar info de jugadores (uso educativo).

Clases clave:
- `MasterMindGame`
- `socketHilo`
- `newSocket`
- `listaEnlazada`

### 8. Ejemplo rápido de sesión
Jugador1:
```
$ python3 TCPclienteP3.py -n Ana -i 127.0.0.1 -p 5000
Bienvenido, Ana
Menu de juego:
...
¿Que desea hacer? C
Configurando partida...
- Espere a que se una un jugador
```
Jugador2:
```
¿Que desea hacer? U
UNIRSE#A continuación la lista de partidas
{'Partida de Ana': 1}
Elija el identificador... 1
```
Jugador1 define turnos:
```
Elije el número de turnos maximos que quieres jugar: 8
```
Jugador2 intenta:
```
Escribe tu combinacion: rgby
TIPO: Turno#COMBINACION: [...]#ACIERTOS: 1#SEMIACIERTOS: 2#TURNO: 1
```

### 9. Solución de problemas (rápido)
- No conecta: confirma IP/puerto y que el servidor muestra “El servidor esta listo...”.
- No hay partidas: un cliente debe crear (C).
- Emojis no visibles: cambia a terminal UTF-8 o adapta a letras.
- Bloqueo esperando: el segundo jugador quizá no eligió ID correcto.
- Error combinación: revisa longitud 4 y letras válidas.

### 10. Mejoras futuras (ideas)
- Reemplazar `pickle` por JSON.
- Añadir logs y pruebas unitarias.
- Parametrizar longitud del código y colores.
- Usar `asyncio` en vez de hilos.
- Ranking persistente y más jugadores.
- Interfaz web / GUI.
- Eliminar globales y usar un gestor de partidas.

### 11. Licencia
Elige una licencia (ej. MIT).  
Ejemplo (resumido):
```
MIT License
Copyright (c) ...
Permission is hereby granted...
```

---

¡Listo! Este README reúne toda la información básica para entender, ejecutar y extender el proyecto. Si necesitas versión en inglés o añadir un diagrama, pídelo sin problema.