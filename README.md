# La garra galáctica

Control web para una máquina de garra con Arduino, 4 servos y un módulo Bluetooth HM-10.

**Abrir el control:** https://rorritoguadarrama-lab.github.io/garra-galactica/

## Cómo usarlo

1. Abre el link en **Chrome para Android** (Safari en iPhone no tiene Web Bluetooth).
2. Toca el ícono de Bluetooth (arriba a la izquierda) y elige el HM-10.
3. Toca el ícono de pantalla completa: la pantalla queda en horizontal.
4. Mantén presionado para mover; al soltar, la garra se detiene.

- **Joystick / Botones:** elige cómo mover la garra en X/Y.
- **⇄:** pasa el joystick al lado izquierdo (para zurdos).
- **Subir / Bajar:** eje Z. **Agarrar / Soltar:** la garra. **Parar:** detiene todo.

## Protocolo

Un byte por comando, enviado por la característica `FFE1` del servicio `FFE0`:

| Comando | Acción |
|---|---|
| `w` / `s` | eje Y |
| `a` / `d` | eje X |
| `q` / `e` | subir / bajar (Z) |
| `c` / `o` | cerrar / abrir garra |
| `!` | parar |

La página repite el comando cada 85 ms mientras se mantiene presionado, porque el Arduino se detiene solo si pasan 240 ms sin recibir nada.
