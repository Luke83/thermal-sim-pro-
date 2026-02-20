# ThermalSim Pro v24.0

Simulatore termico avanzato con supporto per **TIM Anisotropici** (Pyrolytic Graphite Sheet).

## 🚀 Demo Live
**URL**: `https://[TUO-USERNAME].github.io/thermal-sim-pro`

## ✨ Caratteristiche

- **TIM Anisotropici**: Simulazione realistica di PGS (Pyrolytic Graphite Sheet)
  - Conducibilità nel piano (kxy): fino a 1800 W/mK
  - Conducibilità attraverso spessore (kz): 10-26 W/mK
  - Dimensioni variabili per ottimizzare lo spreading
- **Fisica Avanzata**: Calcolo spreading termico 2D nel TIM
- **Curve Ventola**: Punto di lavoro con intersezione sistema/ventola
- **Visualizzazione**: Schema termico interattivo con sovrapposizione layer
- **Export**: Salvataggio configurazioni e dati in JSON

## 📊 Casi d'uso

| Applicazione | Potenza | Die Size | TIM Consigliato |
|------------|---------|----------|-----------------|
| CPU High-End | 250W | 30mm | PGS 50×50mm, 0.15mm |
| GPU Gaming | 300W | 40mm | PGS 60×60mm, 0.2mm |
| LED COB | 50W | 12mm | PGS 20×20mm, 0.1mm |
| MOSFET | 80W | 10mm | PGS 15×15mm, 0.1mm |

## 🔧 Tecnologie

- React 18 + Hooks
- Recharts (visualizzazioni)
- Tailwind CSS (UI)
- Lucide Icons
- Babel (transpiling in-browser)

## 📚 Riferimenti

- [1] Panasonic PGS Graphite Sheet Datasheet
- [2] NeoGraf Graf-Foam Thermal Management
- [3] Fujikura Graphite Sheet Thermal Properties
