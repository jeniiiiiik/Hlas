# Hlas – vlastní české wake wordy „Adél“ a „Adélo“

V tomto repozitáři jsou vlastní modely pro ESPHome `micro_wake_word`.

## Verze modelu Adélo

Soubor `Adélo.tflite` je v projektu označen jako **Adélo 2.1**. Toto označení je verze vydání modelu v projektu; pole `version: 2` v JSON manifestu je verze formátu microWakeWord manifestu a není to číslo vydání modelu.

## Instalace do ESPHome

Pro použití wake wordu „Adélo“ můžeš vložit tuto konfiguraci:

```yaml
micro_wake_word:
  models:
    - model: https://raw.githubusercontent.com/jeniiiiiik/Hlas/main/Ad%C3%A9lo.json
      id: adelo
```

Stejný příklad je uložen v souboru [esphome-example.yaml](esphome-example.yaml).

Pro použití obou modelů „Adél“ a „Adélo“:

```yaml
micro_wake_word:
  models:
    - model: https://raw.githubusercontent.com/jeniiiiiik/Hlas/main/Adel.json
      id: adel
    - model: https://raw.githubusercontent.com/jeniiiiiik/Hlas/main/Ad%C3%A9lo.json
      id: adelo
```

Odkaz `raw.githubusercontent.com` je důležitý: ESPHome potřebuje stáhnout přímo obsah manifestu JSON, nikoli webovou stránku s jeho náhledem.

## Soubory modelů

### Adél
- [Manifest – Adel.json](https://github.com/jeniiiiiik/Hlas/blob/main/Adel.json)
- [Model – Adel.tflite](https://github.com/jeniiiiiik/Hlas/blob/main/Adel.tflite)

### Adélo 2.1
- [Manifest – Adélo.json](https://github.com/jeniiiiiik/Hlas/blob/main/Ad%C3%A9lo.json)
- [Model – Adélo.tflite](https://github.com/jeniiiiiik/Hlas/blob/main/Ad%C3%A9lo.tflite)

Manifest a odpovídající soubor TFLite musí zůstat v repozitáři pod uvedenými názvy.

## Poznámky k trénování

Konfigurace notebooku, kterou jsme nastavili, používá frázi `Adélo` a jazyk `cs_CZ`. Cílem je vytvořit pozitivní trénovací vzorky ze tří Piper hlasů (Jirka, Kasandra a vlastní hlas Adél) a z nich natrénovat jeden společný model.

Samotný výpis z Cell 1 potvrzuje pouze nastavení konfigurace; nepotvrzuje, že Cell 4 skutečně načetl všechny tři hlasy ani že byl model z těchto hlasů nově natrénován. Označení **Adélo 2.1** zde zachovává dosavadní pojmenování modelu a samo o sobě nedokládá nový trénink ze tří hlasů.

Parametry manifestu byly převzaty ze stávající konfigurace projektu; nejsou nezávisle ověřené proti vnitřním metadatům modelu.

Zařízení musí mít samostatně správně nastavený mikrofon a ostatní části hlasové konfigurace. Výsledek rozpoznávání závisí také na mikrofonu, jeho umístění, hluku a nastavení zařízení.
