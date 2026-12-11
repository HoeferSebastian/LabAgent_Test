# Siglent SDS1104X-E – bereits erfolgreich genutzte SCPI-Kommandos

Gerät: `siglent-oszi` (SDS1104X-E, Firmware 7.2.6.1)
Verbindung: USB-TMC, `USB0::0xF4EC::0xEE38::SDSMMDBX2R0883::INSTR`
Stand: 2026-12-11, erzeugt aus der LabAgent-Kommando-Historie (erfolgreiche Kommandos).

## Übersicht (gruppiert)

| Bereich | Kommandos |
|---|---|
| Allgemein | `*IDN?`, `INR?`, `ARM`, `STOP`, `TRMD`/`TRMD?`, `TRSE`, `TRSE?`, `TRDL?` |
| Kanäle | `C1:TRA` (ON/OFF), `C2:TRA`, `C3:TRA`, `C4:TRA`, `C1:VDIV`/`C1:VDIV?`, `C2:VDIV`, `C4:VDIV?`, `C1:OFST?`, `C2:OFST?`, `C2:TRLV`, `C2:TRIG_LEV` |
| Messwerte | `C1:PAVA? ALL`, `C2:PAVA? PKPK`, `C3:PAVA? PKPK`, `C1:PAVA? <Parameter>` |
| Zeitbasis | `TDIV`/`TDIV?` |
| Mathematik/FFT | `MATH ON`, `MATH:FUNC`/`MATH:FUNC?`, `DEFINE EQN,'FFTC1'`, `FFT:ON`, `FFTC`/`FFTC?`, `FFTT`, `FFTU`, `WFSU`/`WFSU?` |
| Waveform-Transfer | `MATH:WF? DAT2` |

## Vollständige Liste

### Identifikation / Allgemein
- `*IDN?` (Query)
- `INR?` (Query)
- `ARM` (Write)
- `STOP` (Write)
- `TRMD AUTO` / `TRMD SINGLE` (Write)
- `TRMD?` (Query)
- `TRSE EDGE,SR,C1,HT,OFF` / `TRSE EDGE,SR,C2,HT,OFF` (Write)
- `TRSE?` (Query)
- `TRDL?` (Query)

### Kanäle
- `C1:TRA ON` / `C1:TRA OFF` (Write)
- `C2:TRA ON` / `C2:TRA OFF` (Write)
- `C3:TRA ON` / `C3:TRA OFF` (Write)
- `C4:TRA ON` / `C4:TRA OFF` (Write)
- `C1:VDIV 10V`, `C1:VDIV 5.0` (Write)
- `C1:VDIV?` (Query)
- `C2:VDIV 2.0` (Write)
- `C4:VDIV?` (Query)
- `C1:OFST?` (Query)
- `C2:OFST?` (Query)
- `C2:TRLV 5.0` (Write)
- `C2:TRIG_LEV 5.0` (Write)

### Messwerte
- `C1:PAVA? ALL` (Query) – liefert MAX, MIN, PKPK, TOP, BASE, MEAN, RMS, …
- `C1:PAVA? <Parameter>` (Query)
- `C2:PAVA? PKPK` (Query)
- `C3:PAVA? PKPK` (Query)

### Zeitbasis
- `TDIV 1MS` (Write)
- `TDIV?` (Query)

### Mathematik / FFT
- `MATH ON` (Write)
- `MATH:FUNC FFT`, `MATH:FUNC ADD`, `MATH:FUNC F`, `MATH:FUNC M1`, `MATH:FUNC F(X)` (Write)
- `MATH:FUNC?` (Query, am häufigsten genutzt)
- `DEFINE EQN,'FFTC1'` (Write)
- `FFT:ON` (Write)
- `FFTC 5kHz` (Write)
- `FFTC?` (Query)
- `FFTT 10kHz` (Write)
- `FFTU DBVRMS` (Write)

### Waveform-Transfer
- `WFSU SP,1,NP,0,FP,0` (Write)
- `WFSU?` (Query)
- `MATH:WF? DAT2` (Query, binärer Block)

## Hinweise
- `C1:VDIV 10V` wurde vom Gerät akzeptiert, ist aber für Signale im mV-Bereich ungeeignet (Auflösung).
- `C3:PAVA?`/`C2:PAVA?` liefern `****`, wenn der Kanal aus ist oder das Signal außerhalb des Messfensters liegt.
- Fehlerhafte Varianten wurden ebenfalls versucht und NICHT verwendet: `C1:TRIG_LEV`, `C2:TRIG_LEV` (nur `C2:TRLV` in der Liste – Schreibweise gerätespezifisch prüfen).

---
Diese Datei wurde manuell aus der LabAgent-Kommando-Historie erzeugt.
