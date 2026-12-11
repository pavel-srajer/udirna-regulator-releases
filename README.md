# Regulace udírny – vydané verze firmwaru

Tento repozitář obsahuje jen **vydané verze firmwaru** (záložka *Releases*) pro OTA
aktualizace regulace udírny na ESP32-S3. Zařízení si odsud samo zjistí novou verzi,
ukáže popis změn a po potvrzení ji nainstaluje.

Každé vydání obsahuje:

| Soubor | Použití |
|---|---|
| `firmware.bin` | OTA aktualizace / ruční nahrání přes webové rozhraní zařízení |
| `udirna-full-X.Y.Z.bin` | kompletní obraz pro první nahrání na čisté ESP32-S3 (adresa 0x0) |
| `SHA256SUMS.txt` | kontrolní součty |

Vydání vytváří automaticky GitHub Actions ze zdrojového repozitáře.
Sem nic ručně nenahrávejte.
