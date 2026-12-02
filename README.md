<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="AC Circuits: Impedance, current and voltage for three AC circuits"></p>

A Java desktop simulator for three fixed AC circuits (series, parallel and mixed). You set the resistance, inductance and capacitance of each component plus the source voltage and frequency, and it works out the missing values. It was made in 2022 as coursework at Universidad Distrital Francisco José de Caldas.

> **Status:** finished in 2022. Kept as an archive; not maintained.

| Series | Parallel | Mixed |
|---|---|---|
| <img src="src/Imagenes/Circuito%20en%20Serie.png" height="110" alt="Series circuit"> | <img src="src/Imagenes/Circuito%20en%20Paralelo.png" height="110" alt="Parallel circuit"> | <img src="src/Imagenes/Circuito%20en%20Mixto.png" height="110" alt="Mixed circuit"> |

## What it does

- Menu to pick the series, parallel or mixed circuit, each with three impedances Z1, Z2 and Z3.
- Inputs per component in ohms, henries and farads, with unit options (kΩ, µH, nH, µF, nF) and frequency in Hz or kHz.
- Computes each impedance from R, X<sub>L</sub> and X<sub>C</sub>, plus the total impedance Zt.
- Series and parallel: total current and the voltage across each impedance.
- Mixed: angular frequency ω, total current, total voltage and the current through Z1.

## Stack

Java (source level 18) · Swing · NetBeans (Ant build)

## Run it

Untested since 2022. Needs JDK 18 or later.

```bash
ant run   # NetBeans Ant script; main class simulador.Simulador
```

Or open the folder as a NetBeans project and run it.

## Structure

```
src/
  simulador/Simulador.java   entry point, opens the menu
  vista/                     Swing windows: Menu, Serie, Paralelo, Mixto and their result screens
  Imagenes/                  circuit diagrams shown in the UI
build/                       compiled classes, committed with the source
build.xml, nbproject/        NetBeans project files
```

## Credits

Carlos Mora.
