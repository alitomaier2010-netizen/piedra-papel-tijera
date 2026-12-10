# **Manual del Usuario — Piedra, Papel o Tijera**

**Proyecto:** Juego Piedra, Papel o Tijera (Actividad 7)

**Institución:** E.E.S.T. N.º 1 «Eduardo Ader» — Vicente López

**Asignatura:** Laboratorio de Programación (LPR) — 5° Año

**Autor:** Maier, Alexis

**Versión:** v1.0.0 | **Fecha:** 30/11/2026

## **Control de versiones**

| Versión | Fecha | Descripción |
| **v1.0.0** | 30/11/2026 | Emisión de la guía inicial del usuario para la versión ejecutable en consola. |

## **1. Requisitos mínimos del sistema**

- **Sistema Operativo:** Windows 10 o Windows 11 (64-bit).
- **Consola de Comandos:** Windows PowerShell o Símbolo del sistema (CMD).
- **Compilador (si compila):** g++ (MinGW-w64) con soporte C++11.
- **Espacio en disco:** 10 MB disponibles (incluye el historial de partidas).

## **2. Guía paso a paso de ejecución**

### **Paso 1: Apertura de la terminal**
Abra la carpeta del proyecto `piedra-papel-tijera`, presione Shift y haga clic derecho en un área vacía. Seleccione "Abrir la ventana de PowerShell aquí".

### **Paso 2: Compilación (si es necesario)**
En la línea de comandos, ejecute:

`g++ -std=c++11 src/main.cpp -o src/piedrapapelotijera.exe`

### **Paso 3: Invocación del ejecutable**
Ingrese la ruta del binario compilado y presione Enter:

`.\src\piedrapapelotijera.exe`

### **Paso 4: Uso del menú**
- **1. Jugar Partida:** ingrese su nombre o nickname y elija 1 (Piedra), 2 (Papel) o 3 (Tijera). El programa muestra la jugada de la computadora y el resultado (Victoria, Derrota o Empate).
- **2. Ver Historial:** muestra todas las partidas guardadas en el disco.
- **3. Salir:** cierra el programa. Los datos ya quedan guardados.

## **3. Persistencia de datos**
Cada partida se guarda en `src/historial_partidas.txt`. El historial se conserva aunque cierre la consola o apague el equipo.

## **4. Resolución de problemas frecuentes (FAQ)**

### **1. El historial aparece vacío.**
- **Causa:** Aún no se jugó ninguna partida.
- **Solución:** Elija la opción 1 y juegue una partida.

### **2. La ventana se cierra al instante.**
- **Causa:** Se ejecutó con doble clic.
- **Solución:** Abra PowerShell y ejecute el comando del Paso 3.

### **3. "g++ no se reconoce como un comando".**
- **Causa:** MinGW no está en el PATH.
- **Solución:** Instale MSYS2/MinGW y agregue la carpeta `bin` al PATH del sistema.

## **5. Referencias**
- cplusplus.com. (2024). Input/output with files. https://cplusplus.com/doc/tutorial/files/
- Maier, A. (2026). Actividad 7: Piedra, papel o tijera (v3.0.0) [Código fuente]. GitHub. https://github.com/alitomaier2010-netizen/piedra-papel-tijera
- Maier, A. (2026). Actividad 7: Piedra, papel o tijera (v3.0.0) [Código fuente]. GitLab. https://gitlab.com/Alitopro/piedra-papel-tijera
