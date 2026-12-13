# Hlas – vlastní české wake wordy „Adél“ a „Adélo“

V tomto repozitáři jsou vlastní modely pro ESPHome `micro_wake_word`.

## Modely

V repozitáři jsou tři modelové balíčky:

- **Adél** – `Adel.json` + `Adel.tflite`
- **Adélo** – `Adélo.json` + `Adélo.tflite`
- **Adélo 2.1** – `Adélo 2.1.json` + `Adélo 2.1.tflite`

U modelu **Adélo 2.1** je číslo 2.1 označení vydání modelu v projektu. Pole `version: 2` v JSON manifestu je verze formátu microWakeWord manifestu, nikoli číslo vydání modelu.

## Instalace do ESPHome

Pro použití modelu **Adélo 2.1** vlož do konfigurace:

```yaml
micro_wake_word:
  models:
    - model: https://raw.githubusercontent.com/jeniiiiiik/Hlas/main/Ad%C3%A9lo%202.1.json
      id: adelo_21
```

Pro použití původního modelu **Adélo**:

```yaml
micro_wake_word:
  models:
    - model: https://raw.githubusercontent.com/jeniiiiiik/Hlas/main/Ad%C3%A9lo.json
      id: adelo
```

Pokud chceš načíst oba modely:

```yaml
micro_wake_word:
  models:
    - model: https://raw.githubusercontent.com/jeniiiiiik/Hlas/main/Ad%C3%A9lo.json
      id: adelo
    - model: https://raw.githubusercontent.com/jeniiiiiik/Hlas/main/Ad%C3%A9lo%202.1.json
      id: adelo_21
```

Odkaz `raw.githubusercontent.com` je důležitý: ESPHome potřebuje stáhnout přímo obsah manifestu JSON, nikoli webovou stránku s jeho náhledem.

Stejný příklad pro aktuální model **Adélo 2.1** je uložen v souboru [esphome-example.yaml](esphome-example.yaml).

## Soubory modelů

### Adél
- [Manifest – Adel.json](https://github.com/jeniiiiiik/Hlas/blob/main/Adel.json)
- [Model – Adel.tflite](https://github.com/jeniiiiiik/Hlas/blob/main/Adel.tflite)

### Adélo
- [Manifest – Adélo.json](https://github.com/jeniiiiiik/Hlas/blob/main/Ad%C3%A9lo.json)
- [Model – Adélo.tflite](https://github.com/jeniiiiiik/Hlas/blob/main/Ad%C3%A9lo.tflite)

### Adélo 2.1
- [Manifest – Adélo 2.1.json](https://github.com/jeniiiiiik/Hlas/blob/main/Ad%C3%A9lo%202.1.json)
- [Model – Adélo 2.1.tflite](https://github.com/jeniiiiiik/Hlas/blob/main/Ad%C3%A9lo%202.1.tflite)
- [Přímý JSON odkaz pro ESPHome](https://raw.githubusercontent.com/jeniiiiiik/Hlas/main/Ad%C3%A9lo%202.1.json)

Manifest a odpovídající soubor TFLite musí zůstat v repozitáři pod uvedenými názvy. Název souboru uvedený v poli `model` v JSON musí přesně odpovídat názvu TFLite souboru.

## Poznámky k trénování

Konfigurace notebooku pro trénování používá frázi `Adélo` a jazyk `cs_CZ`. Cílem je vytvořit pozitivní trénovací vzorky ze tří Piper hlasů (Jirka, Kasandra a vlastní hlas Adél) a z nich natrénovat jeden společný model.

Výpis z Cell 1 potvrzuje pouze nastavení konfigurace; sám o sobě nepotvrzuje, které hlasy byly načteny ani z jakých vzorků byl konkrétní model natrénován.

Parametry manifestu modelu **Adélo 2.1** jsou nastavené podle aktuální konfigurace projektu; nejsou nezávisle ověřené proti vnitřním metadatům TFLite modelu.

Zařízení musí mít samostatně správně nastavený mikrofon a ostatní části hlasové konfigurace. Výsledek rozpoznávání závisí také na mikrofonu, jeho umístění, hluku a nastavení zařízení.
