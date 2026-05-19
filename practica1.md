# Rueporte de Práctica 1: El Lenguaje mBotScript [cite: 4]

## 1. Fase de Análisis Lexicográfico (Scanner) [cite: 49]

### Expresión Regular para Comandos de Acción

Para identificar todos los comandos de acción (`AVANZAR`, `PARAR`, `GIRAR_DER`, `GIRAR_IZQ`) en el código de prueba , la expresión regular (Regex) ideal para colocar en **Regex101.com** [cite: 52] es:

```regex
\b(AVANZAR|PARAR|GIRAR_DER|GIRAR_IZQ)\b
```

```mermaid
graph TD
    Prog[Programa] --> Rep[Ciclo: REPETIR]

    %% Configuración del Ciclo REPETIR
    Rep --> Veces[Iteraciones: 4 VECES]
    Rep --> CuerpoRep[Cuerpo REPETIR]

    %% Contenido dentro de REPETIR
    CuerpoRep --> Inst1[Instrucción: AVANZAR]
    CuerpoRep --> Inst2[Condicional: SI]

    %% Configuración del SI
    Inst2 --> Cond[Condición: OBSTACULO]
    Inst2 --> CuerpoSi[Bloque ENTONCES]

    %% Contenido dentro del SI
    CuerpoSi --> Si1[Instrucción: PARAR]
    CuerpoSi --> Si2[Instrucción: GIRAR_DER]

    %% Estilos visuales
    style Prog fill:#f9f,stroke:#333,stroke-width:2px
    style Rep fill:#bbf,stroke:#333,stroke-width:1px
    style Inst2 fill:#bbf,stroke:#333,stroke-width:1px
```

```
REPETIR 4 VECES {
    AVANZAR;
} FIN_REPETIR

GIRAR_DER;
GIRAR_DER;

REPETIR 4 VECES {
    AVANZAR;
} FIN_REPETIR
PARAR;
```

```mermaid
graph TD
    Prog[Programa] --> Bloque1[Ciclo: REPETIR 4 VECES]
    Prog --> Giro1[Instrucción: GIRAR_DER]
    Prog --> Giro2[Instrucción: GIRAR_DER]
    Prog --> Bloque2[Ciclo: REPETIR 4 VECES]
    Prog --> Fin[Instrucción: PARAR]

    Bloque1 --> Act1[AVANZAR]
    Bloque2 --> Act2[AVANZAR]
```

```python
import cyberpi
import time

# --- Inicio del algoritmo traducido ---

# REPETIR 4 VECES { AVANZAR; } FIN_REPETIR
for i in range(4):
    cyberpi.mbot2.forward(50)
    time.sleep(1) # Pausa implícita recomendada para la ejecución del movimiento

# GIRAR_DER; GIRAR_DER; (Equivalente a media vuelta)
cyberpi.mbot2.turn(50, 90)
time.sleep(1)
cyberpi.mbot2.turn(50, 90)
time.sleep(1)

# REPETIR 4 VECES { AVANZAR; } FIN_REPETIR
for i in range(4):
    cyberpi.mbot2.forward(50)
    time.sleep(1)

# PARAR;
cyberpi.mbot2.EM_stop()
```
