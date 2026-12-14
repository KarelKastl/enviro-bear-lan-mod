# Instalace LAN modu v3.1

Pro instalaci potřebujete Python 3.9 nebo novější. Na Linuxu se hra spouští přes Wine. Pro oba systémy stáhněte stejnou verzi původní hry pro Windows.

## 1. Stáhněte hru od autora

1. Na stránce *Enviro-Bear 2000* klikněte na **Download Now**. [Captain Games na itch.io](https://captaingames.itch.io/enviro-bear-2000)
2. Pokud chcete hru stáhnout zdarma, zvolte **No thanks, just take me to the downloads**.
3. U položky **Windows – EnviroBear2000.zip** klikněte na **Download**. Archiv můžete nechat zabalený.

## 2. Připravte kopii hry s modem

V GitHub repozitáři otevřete **Releases**, vyberte **v3.1** a v části **Assets** stáhněte `EnviroBearMultiplayer-Mod-v3.1.zip`. Rozbalte ho celý a otevřete terminál ve složce se souborem `install_mod.py`.

Ve Windows použijte následující příkaz v PowerShellu.

```powershell
python install_mod.py "$env:USERPROFILE\Downloads\EnviroBear2000.zip"
```

Pokud Windows zná příkaz `py`, můžete použít `py -3` místo `python`. Na Linuxu spusťte instalaci příkazem `python3`.

```bash
python3 install_mod.py "$HOME/Downloads/EnviroBear2000.zip"
```

Pokud prohlížeč uložil archiv jinam nebo mu přidal k názvu číslo, v příkazu zadejte skutečnou cestu k souboru. Instalátor přijímá i cestu ke složce s rozbalenou původní hrou.

Vedle originálu vznikne nová složka `EnviroBear2000-LAN-v3.1`. Otevřete ji a spusťte `BearLobby.exe`. Na Linuxu ve stejné složce spusťte `wine BearLobby.exe`. Všichni hráči použijí stejný balíček modu.

## 3. Založte LAN hru

1. Připojte počítače ke stejné místní síti.
2. **Hostitel** v BearLobby zvolí **LAN — hostitel**, nastaví kolo a klikne na **Vytvořit lobby**. Ostatním pošle IPv4 adresu z okna.
3. **Klient** zvolí **LAN — připojit k hostiteli**, zadá jméno bez diakritiky a IPv4 adresu hostitele a klikne na **Připojit se**.
4. Až hostitel uvidí ostatní v lobby, klikne na **Spustit hru**. Celkem mohou hrát dva až čtyři hráči včetně hostitele.

Po skončení kola každý hráč potvrdí připravenost klávesou **Enter**. Hru lze opustit klávesou **Escape**.

## Když se něco nepodaří

- **Instalátor hlásí neshodu souboru.** Použijte čerstvý Windows ZIP z oficiální stránky. Volba `--check` provede ověření bez instalace.
- **Cílová složka už existuje.** Existující instalaci můžete dál používat nebo pro novou zvolit volnou cestu pomocí `--output "cesta-k-nové-složce"`.
- **Klient se nepřipojí.** Zkontrolujte otevřené hostitelské lobby, IPv4 a místní síť. Na hostiteli při blokování povolte `BearLobby.exe` a `EnviroBearExtended.exe` pro privátní síť. Výchozí TCP porty jsou **28700** a **28701**. Pokud jste port lobby změnili, herní port je o jedna vyšší.
- **Podezření na poškozený ZIP modu.** V **Assets** je také soubor `EnviroBearMultiplayer-Mod-v3.1.zip.sha256`. Jeho hodnotu porovnejte s výsledkem `Get-FileHash .\EnviroBearMultiplayer-Mod-v3.1.zip` v PowerShellu nebo `sha256sum EnviroBearMultiplayer-Mod-v3.1.zip` na Linuxu.
