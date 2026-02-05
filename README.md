# Drone 12S (6S + 6S) with Station 6S x 2 Charging

## Concept Wiring Diagram

```mermaid
flowchart LR
  %% =====================
  %% Batteries
  %% =====================
  subgraph A["6S Battery A"]
    Aplus["A+"]
    Aminus["A-"]
  end

  subgraph B["6S Battery B"]
    Bplus["B+"]
    Bminus["B-"]
  end

  %% =====================
  %% Series Switch (Key)
  %% =====================
  K1["K1 : Series Link Relay / Switch"]

  %% =====================
  %% Drone Flight Input (12S)
  %% =====================
  subgraph F["Drone Power Input (12S)"]
    VINp["12S +"]
    VINm["12S -"]
    FC["ESC / FC"]
  end

  %% =====================
  %% Station Charging Inputs (6S x2)
  %% =====================
  subgraph S["Drone Station Charging"]
    CHGA["6S Charger A"]
    CHGB["6S Charger B"]
  end

  %% ===== Flight Mode Wiring =====
  Aplus --> VINp --> FC --> VINm --> Bminus
  Aminus --> K1 --> Bplus

  %% ===== Charging Mode Wiring =====
  Aplus --> CHGA
  Aminus --> CHGA

  Bplus --> CHGB
  Bminus --> CHGB
```
