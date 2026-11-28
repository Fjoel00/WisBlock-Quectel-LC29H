# WisBlock GNSS Dual-Band L1 + L5 — Quectel LC29H(AA)

Módulo receptor **GNSS multibanda de doble frecuencia (`L1 + L5`)** basado en **Quectel LC29H(AA)**, diseñado en factor de forma **RAKwireless WisBlock Sensor (Slot D)** y optimizado a nivel de hardware para sistemas IoT de **ultra-bajo consumo profundo (`STOP2`)** con corte total de alimentación principal (`VCC_GNSS`), retención de efemérides/RTC por respaldo dedicado (`V_BCKP`) y aislamiento eléctrico sin corrientes de retorno (*Zero Back-Powering*).

![Vista 3D del módulo WisBlock Quectel LC29H](WisBlock-Quectel-LC29H-3D-Model.png)

---

## Características Principales y Arquitectura Hardware

### 1. Gestión de Energía Inteligente y Dominio de Respaldo (`V_BCKP`)
- **Conmutación de carga de ultra-baja fuga (`U2` — `TPS22918DBVR`):** El riel principal `VCC_GNSS` (`3.3 V`) es gobernado por el pin `IO6` del WisBlock Core (`IO6_PWR_EN`, pin `10` de `J1`), con resistor *pull-down* `R2` (`100 kΩ`) a `GND` que garantiza el apagado completo por defecto durante el arranque o sueño profundo (`STOP2`).
- **Retención *Hot Start* en `V_BCKP`:** Alimentado de forma continua desde `VDD_3V3` a través de `R1` (`1 kΩ`) y filtrado local (`C2` `4.7 µF`, `C3` `100 nF`, `C4` `33 pF`), conserva la memoria BBR y el RTC interno del `LC29H(AA)` con consumo de microamperios cuando el riel principal `VCC_GNSS` está cortado.
- **Protección y desacoplo multietapa:** Supresor de transitorios TVS unidireccional `SMF5.0A` (`D1`, `SOD-123F`) a la salida del interruptor de carga, acompañado de banco capacitivo `C5` (`10 µF` 0603), `C6` (`100 nF` 0402) y `C7` (`33 pF` 0402 para supresión RF).

### 2. Interfaz I2C y Aislamiento *Zero Back-Powering*
- **Traslación de nivel bidireccional `3.3 V ↔ 2.8 V` (`Q1`, `Q2` — `BSS138`):** Las líneas `I2C1_SCL` (`J1/7`) e `I2C1_SDA` (`J1/8`) del bus WisBlock (`3.3 V`) se acoplan al bus nativo de `2.8 V` del módulo GNSS (`U1/19` y `U1/18`) mediante MOSFETs de canal N `BSS138` cuyas compuertas están referenciadas a la salida regulada `VDD_EXT` (`2.8 V`, `U1/7`, desacoplada por `C8` `1 µF` y *pull-ups* locales `R3`, `R4` de `4.7 kΩ`). Cuando `U1` se apaga (`VDD_EXT = 0 V`), ambos MOSFETs entran en corte y aíslan en alta impedancia el bus `I2C1`, evitando alimentación parásita desde los *pull-ups* de `3.3 V` de la placa base.
- **Reset *Open-Collector* seguro (`Q3` — `MMBT3904`):** El control `IO5_RESET` (`J1/12`) excita un transistor NPN `MMBT3904` (`R5` `4.7 kΩ` en base, `R6` `47 kΩ` *pull-down*) que actúa en colector abierto sobre `RESET_GNSS` (`U1/8`), impidiendo inyección de corriente hacia el módulo apagado.
- **Interfaz de depuración `UART1`:** Puntos de prueba superficiales de `Ø 1.0 mm` en `F.Cu` para `TXD1` (`TP1` → `U1/20`) y `RXD1` (`TP2` → `U1/21`), destinados a diagnóstico NMEA y actualización de firmware.

### 3. Etapa RF de `50 Ω` Controlada y *Bias-Tee* para Antena Activa
- **Línea de transmisión GCPW de `50 Ω`:** Pista RF coplanar aterrizada de **`0.33 mm`** de ancho en `F.Cu`, referenciada directamente al plano sólido e ininterrumpido de `GND` en `In1.Cu` sobre dieléctrico prepreg `7628` (`0.2104 mm`), rodeada de *via stitching* perimetral hacia el conector coaxial **`U.FL-R-SMT-1(10)`** (`J2`).
- **Protección ESD de ultra-baja capacitancia (`D2` — `PESD5V0H1BLG-QZ`):** Diodo TVS bidireccional en encapsulado `SOD-882` con capacitancia típica de **`0.25 pF`**, preservando la adaptación de retorno en las bandas `L1` (`1575.42 MHz`) y `L5` (`1176.45 MHz`).
- **Bloqueo DC, red $\Pi$ e inyección *Bias-Tee*:**
  - **Bloqueo DC:** Capacitor serie `C13` (`100 pF` C0G/NP0) a la entrada `RF_IN_GNSS` (`U1/11`) que aísla el front-end LNA interno de la tensión DC de antena.
  - **Red $\Pi$ de adaptación:** `R8` (`0 Ω` 0402) montado en serie junto a huellas `C11` y `C12` (`DNP`) reservadas para ajuste fino de impedancia si se requiere con carcasas o antenas específicas.
  - **Alimentación de antena activa (*Bias-Tee*):** Desde la salida interna `VDD_RF_GNSS` (`U1/9`, ~`3.3 V`), la corriente atraviesa el resistor serie de amortiguamiento/limitación `R7` (`22 Ω`), se filtra a masa mediante `C9` (`100 nF`) + `C10` (`100 pF`) y se inyecta a la línea RF a través del inductor de choque RF `L1` (`68 nH` 0402) hacia el puerto `J2`.

---

## Asignación de Pines — Conector WisBlock Sensor (`J1` en Slot D)

| Pin `J1` | Señal en Módulo | Dominio Eléctrico | Función |
| :---: | :--- | :---: | :--- |
| `9`, `16` | `VDD_3V3` | `3.3 V` | Entrada principal de alimentación desde WisBlock Base (`VIN` de `U2` y alimentación continua de `V_BCKP`) |
| `2` (+ escudos) | `GND` | `0 V` | Referencia común de masa y retorno RF |
| `7` | `I2C1_SCL` | `3.3 V` ↔ `2.8 V` | Reloj I2C (aislado vía `Q1` `BSS138`) |
| `8` | `I2C1_SDA` | `3.3 V` ↔ `2.8 V` | Datos I2C (aislado vía `Q2` `BSS138`) |
| `10` | `IO6_PWR_EN` | `3.3 V` CMOS | Habilitación del Load Switch `U2` (`HIGH` = `VCC_GNSS` activo; `LOW`/Hi-Z = apagado `STOP2`) |
| `12` | `IO5_RESET` | `3.3 V` CMOS | Reset hardware activo en alto sobre `Q3` (`MMBT3904` *Open-Collector* → `RESET_GNSS` activo en bajo) |

---

## Especificaciones de PCB y Fabricación (JLCPCB)

| Parámetro | Especificación |
| :--- | :--- |
| **Dimensiones físicas** | `38.50 × 19.00 mm` (formato extendido para WisBlock **Slot D**, sin perforación de fijación `M1.2`) |
| **Número de capas** | 4 capas (`F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu`) |
| **Espesor nominal de PCB** | `1.6 mm` |
| **Stackup oficial JLCPCB** | **`JLC04161H-7628`** (`F.Cu` `1 oz` / prepreg `7628` `0.2104 mm`, $\varepsilon_r = 4.6$ / `In1.Cu` `0.5 oz` / núcleo `1.065 mm` / `In2.Cu` `0.5 oz` / prepreg `7628` `0.2104 mm` / `B.Cu` `1 oz`) |
| **Distribución de planos** | `F.Cu`: Componentes SMD + RF GCPW / `In1.Cu`: Plano `GND` continuo / `In2.Cu`: Rutas de potencia y control / `B.Cu`: Conector WisBlock `J1` + plano `GND` |
| **Ancho de línea RF (`50 Ω`)** | `0.33 mm` (guía coplanar aterrizada en `F.Cu` referenciada a `In1.Cu`) |
| **Modalidad de ensamblaje PCBA** | **Single-Sided — Top Side (`F.Cu`) únicamente** (20 líneas BOM / 28 componentes SMD activos) |
| **Componentes excluidos de PCBA** | `J1` (`FBB04004-M24S1003K6M` en `B.Cu`, soldadura manual posterior), `C11` y `C12` (`DNP` red $\Pi$), `TP1` y `TP2` (pads de prueba `UART1`) |
| **Acabado superficial sugerido** | `ENIG` o `HASL Lead-Free` (máscara antisoldante verde mate o estándar) |

### Vistas del Layout de 4 Capas

| Layout General | Capa `F.Cu` (Top + RF) |
| :---: | :---: |
| ![Layout General](WisBlock-Quectel-LC29H.png) | ![Capa F.Cu](WisBlock-Quectel-LC29H-F.Cu.png) |
| **Capa `In1.Cu` (Plano `GND` RF)** | **Capa `In2.Cu` (Potencia y Señales)** |
| ![Capa In1.Cu](WisBlock-Quectel-LC29H-In1.Cu.png) | ![Capa In2.Cu](WisBlock-Quectel-LC29H-In2.Cu.png) |
| **Capa `B.Cu` (Conector WisBlock `J1`)** | |
| ![Capa B.Cu](WisBlock-Quectel-LC29H-B.Cu.png) | |

---

## Resumen de BOM para PCBA (`F.Cu`)

| Designadores | Valor / MPN | Encapsulado | Código LCSC | Función |
| :--- | :--- | :--- | :---: | :--- |
| `U1` | `Quectel LC29H(AA)` | `LCC-24 (16.0×12.2 mm)` | `C5249031` | Receptor GNSS Dual-Band `L1 + L5` |
| `U2` | `TPS22918DBVR` | `SOT-23-6` | `C132277` | Load Switch de alimentación `VCC_GNSS` |
| `J2` | `U.FL-R-SMT-1(10)` | `U.FL SMT` | `C88373` | Conector coaxial RF `50 Ω` |
| `Q1, Q2` | `BSS138` | `SOT-23` | `C7828` | Level Shifter I2C `3.3 V ↔ 2.8 V` |
| `Q3` | `MMBT3904` | `SOT-23` | `C20526` | Driver *Open-Collector* de `RESET_GNSS` |
| `D1` | `SMF5.0A` | `SOD-123F` | `C486734` | Protección TVS en riel `VCC_GNSS` |
| `D2` | `PESD5V0H1BLG-QZ` | `SOD-882` | `C113584` | Protección ESD RF (`0.25 pF`) |
| `L1` | `68 nH` | `0402` | `C86049` | Choque RF del *Bias-Tee* |
| `C1, C8` | `1 µF` | `0402` | `C52923` | Desacoplo `VIN` (`U2`) y `VDD_EXT` (`U1`) |
| `C2` | `4.7 µF` | `0603` | `C19666` | Reserva capacitiva en `V_BCKP` |
| `C3, C6, C9` | `100 nF` | `0402` | `C1525` | Desacoplo HF en `V_BCKP`, `VCC_GNSS` y `VDD_RF` |
| `C4, C7` | `33 pF` | `0402` | `C1562` | Bypass RF en alimentación |
| `C5` | `10 µF` | `0603` | `C19702` | Capacitor bulk en `VCC_GNSS` |
| `C10, C13` | `100 pF` | `0402` | `C1546` | Filtrado `VDD_RF` y bloqueo DC RF |
| `R1` | `1 kΩ` | `0402` | `C11702` | Alimentación serie hacia `V_BCKP` |
| `R2` | `100 kΩ` | `0402` | `C25741` | Pull-down en `IO6_PWR_EN` |
| `R3, R4, R5` | `4.7 kΩ` | `0402` | `C25900` | Pull-ups I2C (`2.8 V`) y base de `Q3` |
| `R6` | `47 kΩ` | `0402` | `C25792` | Pull-down en base de `Q3` |
| `R7` | `22 Ω` | `0402` | `C23345` | Limitación/amortiguamiento serie `VDD_RF` |
| `R8` | `0 Ω` | `0402` | `C17168` | Puente serie en red $\Pi$ de RF |

> **Nota de ensamble manual (`B.Cu`):** El conector WisBlock de 24 pines **`J1` (`TXGA FBB04004-M24S1003K6M`)** está excluido deliberadamente de `BOM_JLCPCB.csv` y `CPL_JLCPCB.csv` para evitar el recargo de ensamblaje SMT de doble cara en JLCPCB y debe soldarse manualmente en la cara inferior (`B.Cu`) una vez recibidas las placas.

---

## Estructura del Repositorio

```text
WissBlock-Quectel-LC29H/
├── WissBlock-Quectel-LC29H.kicad_pro       # Configuración del proyecto KiCad 9, clases de red y reglas DRC
├── WissBlock-Quectel-LC29H.kicad_sch       # Esquemático electrónico completo con códigos LCSC asignados
├── WissBlock-Quectel-LC29H.kicad_pcb       # Diseño PCB de 4 capas (stackup JLC04161H-7628, 38.50 × 19.00 mm)
├── fp-lib-table / sym-lib-table            # Tablas de librerías locales de huellas y símbolos del proyecto
├── Librerias/                              # Símbolos (.kicad_sym), huellas (.kicad_mod) y modelos STEP 3D dedicados
├── EasyEDA.kicad_sym / .pretty / .3dshapes # Recursos auxiliares de librería y modelos 3D
├── fabrication_jlcpcb/                     # Paquete definitivo listo para ordenar PCB + PCBA en JLCPCB
│   ├── WissBlock-Quectel-LC29H_Gerbers.zip # Gerbers (10 capas: 4 Cu, Masks, F.Paste, Silkscreens, Edge.Cuts) + Excellon (.drl PTH/NPTH en mm)
│   ├── BOM_JLCPCB.csv                      # Lista de materiales agrupada con códigos LCSC (solo componentes activos F.Cu)
│   └── CPL_JLCPCB.csv                      # Archivo Pick & Place en mm (Layer = Top únicamente, 0 componentes en Bottom)
├── WisBlock-Quectel-LC29H*.png             # Renders 3D y capturas por capa del layout final
├── .gitignore                              # Exclusión de bloqueos, respaldos y cachés locales de KiCad
└── README.md                               # Documentación técnica y guía de fabricación
```

---

## Guía Rápida de Pedido en JLCPCB (PCB + PCBA Top Side)

1. **Subir archivos Gerber y configurar el PCB desnudo:**
   - Ingresar a [JLCPCB Order](https://cart.jlcpcb.com/quote) y cargar [`fabrication_jlcpcb/WissBlock-Quectel-LC29H_Gerbers.zip`](fabrication_jlcpcb/WissBlock-Quectel-LC29H_Gerbers.zip).
   - Verificar que se detecten automáticamente **4 Layers** y dimensiones **`38.50 × 19.00 mm`** con espesor **`1.6 mm`**.
   - En **Impedance Control**, seleccionar **`Yes`** y elegir el stackup estándar **`JLC04161H-7628`**.
2. **Habilitar ensamblaje SMT de una sola cara (`F.Cu`):**
   - Activar el interruptor **PCB Assembly**.
   - Seleccionar **Assembly Side:** **`Top Side`** y **PCBA Type:** **`Economic`** (evita costos de doble cara dado que `J1` se suelda manualmente en `B.Cu`).
3. **Cargar lista de materiales y archivo de posicionamiento:**
   - En el paso de carga de componentes, subir [`fabrication_jlcpcb/BOM_JLCPCB.csv`](fabrication_jlcpcb/BOM_JLCPCB.csv) como **BOM File** y [`fabrication_jlcpcb/CPL_JLCPCB.csv`](fabrication_jlcpcb/CPL_JLCPCB.csv) como **CPL File**.
   - Confirmar que las 20 líneas de componentes (28 emplazamientos en `Top`) queden emparejadas con sus códigos `LCSC` (si se requiere ajustar la alternativa `0402` de `22 Ω` en `R7` según stock de JLCPCB, puede seleccionarse directamente en la tabla de partes).
4. **Inspección final DFM 3D y acabado:**
   - Revisar en el visor **3D / DFM Placement Preview** de JLCPCB la orientación de pin 1 / polaridad de `U1` (`LC29H`), `U2` (`TPS22918DBVR`), `D1` (`SMF5.0A`), `D2` (`PESD5V0H1BLG-QZ`), `Q1`–`Q3` y el conector `J2` (`U.FL`).
   - Al recibir el lote ensamblado, soldar manualmente el conector B2B `J1` (`FBB04004-M24S1003K6M`) sobre sus pads en `B.Cu`.
