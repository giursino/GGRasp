# 26/12/2026 - Home Assistant: KNX, stazione meteo e irrigazione

Dopo il ripristino sulla SanDisk 32 GB e' stata ripulita la configurazione di Home Assistant
(repository `hass`). Tutte le modifiche YAML sono in commit; l'irrigazione ha anche il tag
`irrigazione-2026-12-26` come punto di ritorno sicuro.

## Fatto

| Area | Intervento | Esito |
| --- | --- | --- |
| knxd | Le due interfacce USB Vimar (KNX `28c2:001a`, By-me `c251:1101`) avevano scambiato numero: scambiate fisicamente, la KNX e' di nuovo `Device 004` | knxd attivo |
| KNX | Termostato giorno sul Multisensore XT: setpoint `4/2/63`, valvola riscaldamento `4/2/50`, fancoil `4/2/51`; clima senza `on_off_state_address` e senza `4/2/52` (velocita' fancoil, 1 byte) | nessun errore di payload |
| KNX | Nuovi sensori dalla stazione meteo 01546: `sensor.temperatura_esterna` (`4/1/131`) e `binary_sensor.pioggia` (`4/1/130`) | Muffa, automazione finestre e grafico riscaldamento di nuovo funzionanti |
| KNX | `sync_state: false` sulle quattro valvole del clima, che non rispondono alla lettura (gli switch KNX non hanno questa opzione) | meno avvisi all'avvio |
| HA | Entita' orfane del vecchio termostato eliminate, `_2` rinominate; dashboard CasaGG corretta | nessun avviso in dashboard |
| HA | Rimossi OpenWeatherMap (API 2.5 chiusa a giugno 2024) e integrazione LG webOS; sensori potenza con `availability_template` | — |
| browser_mod | 2.2.1 con configurazione della 1.x (`Migration handler not found`): tolto il blocco YAML, integrazione ricreata da interfaccia, rimossa la risorsa `/browser_mod.js` | popup dell'irrigazione funzionanti |
| Irrigazione | Commit dell'aggiornamento a HA-Irrigation-Version2 (inizio 2023) rimasto fuori dal repository da mesi | commit `ff68412`, tag |
| Irrigazione | Storico zone sulle valvole KNX (l'originale usa dal 11/2022 nomi fissi dell'autore, `switch.garden_irrigation_relay_zoneN`), tolti i pulsanti Logging (non installato), creato `sensor.night_or_day`, corretta la scheda "Irrigation Controller" senza sensore Wi-Fi | commit `856a507` |
| Irrigazione | Pioggia misurata in **ore** dalla stazione KNX (rileva solo pioggia si'/no, niente mm): `history_stats` su `binary_sensor.pioggia` per oggi e ieri, unita' da mm a h, etichette "(hours)" | commit su `hass` |

## Impostazioni dell'irrigazione (da interfaccia, non nel repository)

* Weather Sensors: Raining Now `binary_sensor.pioggia`, Rain Today `sensor.ore_pioggia_oggi`,
  Rain Yesterday `sensor.ore_pioggia_ieri`, Current Temperature `sensor.temperatura_esterna`.
* Rainfall: soglia 3 h, storico 1 giorno con ieri al 50%, "Ignore schedules if it is raining" attivo.
* General: durata minima 30 s e massima 15 min dopo la regolazione meteo.
* Cicli: Pomeriggio mer e sab alle 14:35 con le tre zone (5, 3 e 4 min) e "Adjust For Rainfall";
  Mattino disattivato.

Riduzione: moltiplicatore = 1 - (ore oggi + 50% ore ieri) / 3; a 3 h l'irrigazione salta.

## Da fare in primavera 2027

- [ ] Separare i cicli: Pomeriggio con la sola zona Piante esterne e "Adjust For Rainfall"; Mattino
      (es. 10:00) con Loggiato e Loggiato Sud, al coperto, senza "Adjust For Rainfall".
- [ ] Attivare "Adjust For Temperature" con la temperatura misurata (Use Forecast su misurata,
      storico 0 giorni, baseline 20 °C).
- [ ] Tarare la soglia della pioggia con la prova del dito (3-5 cm) prima dei cicli e, se serve, un
      pluviometro manuale; Loggiato Sud, al sole, potrebbe richiedere una durata di base maggiore.
- [ ] Dopo i primi giorni di pioggia verificare che a mezzanotte le ore di "Yesterday" passino in
      "Two days ago".
- [ ] Dopo la migrazione a 64 bit: aggiornare l'irrigazione al progetto originale (37 commit fino a
      06/2026) e riapplicare gli adattamenti locali di questa pagina.

## Note

* Meteo "Eccezionale" di notte: la stazione invia "e' notte" con 1 = notte, l'integrazione KNX si
  aspetta 1 = giorno e non permette di invertirlo. Lasciato cosi'.
* La riga "Irrigation Controller" e "Disable switches" riguardano una centralina Wi-Fi: per le prove
  senza aprire le valvole usare `input_boolean.irrigation_disable_switches`.
