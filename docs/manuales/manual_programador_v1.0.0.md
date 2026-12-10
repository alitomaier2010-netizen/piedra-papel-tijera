# **Manual Técnico del Programador — Piedra, Papel o Tijera**

**Proyecto:** Juego Piedra, Papel o Tijera (Actividad 7)

**Institución:** E.E.S.T. N.º 1 «Eduardo Ader» — Vicente López

**Asignatura:** Laboratorio de Programación (LPR) — 5° Año

**Docente:** Mansilla Muñoz York Elías

**Autor / Grupo:** Maier, Alexis

**Fecha:** 30/11/2026 | **Versión:** v1.0.0

## **Control de versiones y changelog**

| Versión | Fecha | Autor | Descripción de cambios |
| **v1.0.0** | 30/11/2026 | Alexis Maier | Versión inicial: juego con struct y persistencia en disco. |

## **1. Arquitectura del sistema y entorno de desarrollo**

### **Requisitos del entorno**
- **Compilador:** g++ (MinGW-w64) con estándar C++11.
- **IDE recomendado:** Visual Studio Code con extensión C/C++.
- **Shell:** Windows PowerShell.

### **Estructura de directorios del repositorio**
- `src/main.cpp` — código fuente principal.
- `src/historial_partidas.txt` — archivo de persistencia (generado en ejecución).
- `docs/` — informe y manuales.
- `capturas/` — evidencias de ejecución.
- `.github/workflows/mirror-gitlab.yml` — espejo automático a GitLab.

## **2. Modelo de datos**

`struct Partida { int idPartida; string jugador; string eleccionJugador; string eleccionIA; string resultado; };`

Cada partida almacena el identificador, el nombre del jugador, la jugada del usuario, la jugada de la IA y el resultado.

## **3. Documentación de módulos y funciones (src/main.cpp)**

- `main()`: inicializa `srand(time(0))`, muestra el menú en un `do...while` hasta que se elige la opción 3.
- `jugarPartida(int& contadorID)`: crea la `Partida`, lee el nombre (`cin.ignore()` + `getline`), pide la jugada, genera la jugada de la IA con `rand() % 3 + 1`, evalúa el resultado y llama a `guardarEnDisco`.
- `guardarEnDisco(const Partida& p)`: abre `src/historial_partidas.txt` con `ofstream` en modo `ios::app` y escribe una línea CSV.
- `leerHistorialDisco()`: abre el archivo con `ifstream`, lee campos con `getline(archivo, campo, ',')` y muestra el historial.

## **4. Persistencia**
La RAM es volátil (los datos se pierden al cerrar el proceso). El archivo `.txt` en disco es no volátil y conserva el historial entre ejecuciones. El modo `ios::app` agrega registros al final sin borrar los anteriores.

## **5. Instrucciones de compilación y depuración**

`g++ -std=c++11 src/main.cpp -o src/piedrapapelotijera.exe`
`.\src\piedrapapelotijera.exe`

**Diagnóstico de errores frecuentes:**
- `g++ no se reconoce`: agregar MinGW al PATH y reiniciar la consola.
- El historial no se crea: verificar permisos de escritura en la carpeta `src/`.

## **6. Referencias**
- cplusplus.com. (2024). Input/output with files. https://cplusplus.com/doc/tutorial/files/
- Maier, A. (2026). Actividad 7: Piedra, papel o tijera (v3.0.0) [Código fuente]. GitHub. https://github.com/alitomaier2010-netizen/piedra-papel-tijera
- Maier, A. (2026). Actividad 7: Piedra, papel o tijera (v3.0.0) [Código fuente]. GitLab. https://gitlab.com/Alitopro/piedra-papel-tijera
