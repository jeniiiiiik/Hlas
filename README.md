# Hlas – vlastní wake word „Adél“

V tomto repozitáři je vlastní model **Adél** pro ESPHome `micro_wake_word`.

## Instalace do ESPHome

1. Ověř, že tvoje zařízení a konfigurace ESPHome podporují komponentu `micro_wake_word`.
2. V ESPHome otevři YAML konfiguraci svého zařízení.
3. Do konfigurace přidej tento blok:

```yaml
micro_wake_word:
  models:
    - model: https://raw.githubusercontent.com/jeniiiiiik/Hlas/main/Adel.json
      id: adel
```

4. Ulož konfiguraci a proveď instalaci (Install) do zařízení.
5. Po spuštění zkontroluj log ESPHome, zda se model načetl a zda zařízení rozpoznává vyslovené „Adél“.

> **Proč je v adrese `raw.githubusercontent.com`?** ESPHome potřebuje stáhnout přímo obsah manifestu JSON, nikoli webovou stránku s jeho náhledem. Odkaz na `github.com/.../blob/...` je určený pro zobrazení souboru v prohlížeči; odkaz `raw.githubusercontent.com` poskytuje jeho surový obsah.

## Co musí být v konfiguraci zařízení

Tento blok přidává pouze model wake word. Zařízení musí mít také správně nastavený mikrofon a ostatní části hlasové konfigurace podle použitého hardwaru a projektu. Pokud mikrofon ještě v ESPHome nefunguje, nejprve zprovozni jeho konfiguraci.

## Soubory modelu

- [Manifest ESPHome – Adel.json](https://github.com/jeniiiiiik/Hlas/blob/main/Adel.json)
- [Model – Adel.tflite](https://github.com/jeniiiiiik/Hlas/blob/main/Adel.tflite)

Manifest odkazuje na `Adel.tflite` ve stejném GitHub repozitáři. Při použití v ESPHome proto ponech oba soubory v repozitáři a zachovej jejich názvy.

## Poznámka

Model byl natrénován pro českou frázi „Adél“. Výsledek rozpoznávání závisí také na mikrofonu, jeho umístění, hluku v místnosti a nastavení zařízení.
