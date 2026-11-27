# Piedra, Papel o Tijera — Persistencia de datos con struct + fstream

**Actividad 7 — Mini juego «Piedra, Papel o Tijera» con persistencia de datos** · Laboratorio de Programación · 5.º 3.ª A-B · E.E.S.T. N.º 1 «Eduardo Ader»

Juego de consola contra la «IA» (elección aleatoria). Cada partida se guarda en un `struct Partida`
y se persiste en `src/historial_partidas.txt` (formato CSV, modo *append* con `ios::app`).
La opción 2 del menú recupera el historial completo desde el disco aunque se haya cerrado el programa.

- Estudiante: **Alexis Maier**
- Integrantes del grupo: Alexis Maier (individual)

## Datos institucionales

- **Institución:** E.E.S.T. N.º 1 «Eduardo Ader» — Vicente López
- **Curso:** 5.º 3.ª A-B
- **Materia:** Laboratorio de Programación (LPR)
- **Profesor:** Prof. York
- **Actividad:** 7 — Mini juego piedra, papel o tijera con persistencia

## Presentación de la Actividad

Juego de consola que usa struct y fstream para guardar partidas en un archivo CSV y recuperarlas al reabrir el programa.

## Integrantes y roles

| Integrante | Rol / tarea asignada | Aporte individual |
|---|---|---|
| Alexis Maier | Lógica del juego, persistencia con fstream, capturas de reapertura e informe | [piedra-papel-tijera](https://github.com/alitomaier2010-netizen/piedra-papel-tijera) |

## Requisitos e instalación

1. **Git** instalado para clonar el repositorio.
2. **Editor de código** (VS Code con extensiones de C/C++, o Visual Studio Community).
3. **Compilador g++** (MinGW-w64 / MSYS2) agregado al `PATH` del sistema.
4. Clonar y situarse en el directorio:

```bash
git clone https://github.com/alitomaier2010-netizen/piedra-papel-tijera.git
cd piedra-papel-tijera
```

## Estructura

```
piedrapapelotijera/
├── .gitattributes
├── .gitignore
├── LICENSE
├── README.md
├── capturas/
│   ├── jugada_consola.png          menú y partidas jugadas
│   ├── persistencia_reapertura.png programa reabierto mostrando el historial
│   └── archivo_disco.png           contenido del .txt en el disco
├── docs/
│   ├── InformeEEST1_LPR2026_ACT07_G03_Informe_v1.0.0.pdf
│   ├── CHANGELOG.md
│   └── manuales/
│       ├── manual_programador_v1.0.0.{md,pdf}
│       └── manual_usuario_v1.0.0.{md,pdf}
└── src/
    ├── main.cpp
    └── historial_partidas.txt
```

## Compilar y ejecutar (PowerShell, desde la raíz del repositorio)

```
g++ -std=c++11 src/main.cpp -o src/piedrapapelotijera.exe
.\src\piedrapapelotijera.exe
```

> El programa abre `src/historial_partidas.txt` con ruta relativa, por lo que debe ejecutarse desde la raíz del repositorio.

**Espejo automático:** https://gitlab.com/Alitopro/piedra-papel-tijera
