# Hlas – vlastní české wake wordy „Adél“ a „Adélo“

V tomto repozitáři jsou vlastní modely pro ESPHome `micro_wake_word`.

## Instalace do ESPHome

Do YAML konfigurace zařízení přidej model nebo oba modely:

```yaml
micro_wake_word:
  models:
    - model: https://raw.githubusercontent.com/jeniiiiiik/Hlas/main/Adel.json
      id: adel
    - model: https://raw.githubusercontent.com/jeniiiiiik/Hlas/main/Adélo.json
      id: adelo
```

Pokud chceš používat pouze jeden model, ponech jen odpovídající položku.

Odkaz `raw.githubusercontent.com` je důležitý: ESPHome potřebuje stáhnout přímo obsah manifestu JSON, nikoli webovou stránku s jeho náhledem.

## Soubory modelů

### Adél
- [Manifest – Adel.json](https://github.com/jeniiiiiik/Hlas/blob/main/Adel.json)
- [Model – Adel.tflite](https://github.com/jeniiiiiik/Hlas/blob/main/Adel.tflite)

### Adélo
- [Manifest – Adélo.json](https://github.com/jeniiiiiik/Hlas/blob/main/Ad%C3%A9lo.json)
- [Model – Adélo.tflite](https://github.com/jeniiiiiik/Hlas/blob/main/Ad%C3%A9lo.tflite)

Manifest a odpovídající soubor TFLite musí zůstat v repozitáři pod uvedenými názvy.

## Poznámky

Tento blok přidává pouze modely wake word. Zařízení musí mít samostatně správně nastavený mikrofon a ostatní části hlasové konfigurace. Výsledek rozpoznávání závisí také na mikrofonu, jeho umístění, hluku a nastavení zařízení.

Parametry manifestů byly převzaty ze stávající konfigurace projektu; nejsou zde nezávisle ověřené proti vnitřním metadatům modelů.
