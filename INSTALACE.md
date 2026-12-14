# Instalace LAN modu v3.1

Pro Windows i Linux stáhněte původní ZIP hry pro Windows.

## 1. Stáhněte hru od autora

1. Na stránce *Enviro-Bear 2000* klikněte na **Download Now**. [Captain Games na itch.io](https://captaingames.itch.io/enviro-bear-2000)
2. Pokud chcete hru stáhnout zdarma, zvolte **No thanks, just take me to the downloads**.
3. U položky **Windows – EnviroBear2000.zip** klikněte na **Download**. Archiv můžete nechat zabalený.

## 2. Nainstalujte mod ve Windows

1. Na GitHubu otevřete [`Install-LAN-Mod.exe`](Install-LAN-Mod.exe) a stáhněte jej tlačítkem pro stažení souboru. Pokud jste použili **Code → Download ZIP**, rozbalte stažený ZIP jednou. Instalátor je hned v hlavní složce.
2. Spusťte `Install-LAN-Mod.exe` a vyberte původní `EnviroBear2000.zip` z itch.io.
3. Instalátor vytvoří vedle původního ZIPu složku `EnviroBear2000-LAN-v3.1` a zobrazí její přesnou cestu. Otevřete složku a spusťte `BearLobby.exe`.

Pokud už složka existuje, instalátor pro novou kopii přidá k názvu číslo. Stávající instalaci zachová.

### Linux a Wine

Stáhněte a rozbalte [balíček s instalátorem pro Python](release/EnviroBearMultiplayer-Mod-v3.1.zip). Pokud jste použili **Code → Download ZIP**, najdete ho uvnitř rozbaleného repozitáře ve složce `release`. S Pythonem 3.9 či novějším spusťte ve složce obsahující `install_mod.py` následující příkaz se skutečnou cestou k původnímu ZIPu.

```bash
python3 install_mod.py "/cesta/k/EnviroBear2000.zip"
```

V nové složce `EnviroBear2000-LAN-v3.1` spusťte `wine BearLobby.exe`. Všichni hráči použijí stejnou verzi modu.

## 3. Založte LAN hru

1. Připojte počítače ke stejné místní síti.
2. **Hostitel** v BearLobby zvolí **LAN — hostitel**, nastaví kolo a klikne na **Vytvořit lobby**. Ostatním pošle IPv4 adresu z okna.
3. **Klient** zvolí **LAN — připojit k hostiteli**, zadá jméno bez diakritiky a IPv4 adresu hostitele a klikne na **Připojit se**.
4. Až hostitel uvidí ostatní v lobby, klikne na **Spustit hru**. Celkem mohou hrát dva až čtyři hráči včetně hostitele.

Po skončení kola každý hráč potvrdí připravenost klávesou **Enter**. Hru lze opustit klávesou **Escape**.

## Když se něco nepodaří

- **Instalátor hlásí neshodu souboru.** Použijte čerstvý Windows ZIP z oficiální stránky. U instalátoru pro Python lze přidat `--check` pro ověření bez instalace nebo `--output "cesta-k-nové-složce"` pro výběr jiného cíle.
- **Klient se nepřipojí.** Zkontrolujte otevřené hostitelské lobby, IPv4 a místní síť. Na hostiteli při blokování povolte `BearLobby.exe` a `EnviroBearExtended.exe` pro privátní síť. Výchozí TCP porty jsou **28700** a **28701**. Pokud jste port lobby změnili, herní port je o jedna vyšší.
- **Podezření na poškozený ZIP modu pro Python.** Ve složce `release` je [kontrolní součet](release/EnviroBearMultiplayer-Mod-v3.1.zip.sha256). Jeho hodnotu porovnejte s výsledkem `Get-FileHash .\EnviroBearMultiplayer-Mod-v3.1.zip` v PowerShellu nebo `sha256sum EnviroBearMultiplayer-Mod-v3.1.zip` na Linuxu.
