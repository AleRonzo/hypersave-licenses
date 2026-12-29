# Licenze di HyperSave

`licenses.json` elenca i PC attivi. L'elenco è pubblico: nelle note non vanno inseriti nomi o altri dati personali.

| Operazione | Modifica |
|---|---|
| Attivare | Sostituire `INSERIRE-CHIAVE-…` con la chiave del PC, o aggiungere una riga |
| Allungare | Cambiare `until`: ultimo giorno valido, nel formato `AAAA-MM-GG` |
| Senza scadenza | `"until": "mai"` |
| Revocare | Togliere la riga |

La chiave si trova in HyperSave, **Sistema › Licenza**. Prima dell'installazione si ricava in PowerShell:

```powershell
$g=(Get-ItemProperty 'HKLM:/SOFTWARE/Microsoft/Cryptography').MachineGuid.Trim().ToUpperInvariant();$h=[Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::UTF8.GetBytes('HyperSave/licenza/1|'+$g));$a='ABCDEFGHJKLMNPQRSTUVWXYZ23456789';$k='HS';for($i=0;$i -lt 16;$i++){if($i%4 -eq 0){$k+='-'};$k+=$a[$h[$i]%32]};$k
```
