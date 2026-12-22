# Pietro Mezzaroba

Radio, antenne, telefoni e firmware per cose che non dovrebbero averne uno. Di giorno integrazione SAP, di sera la chiavetta RTL-SDR.

[www.pietromezza.com](https://www.pietromezza.com) · [LinkedIn](https://www.linkedin.com/in/pietro-mezzaroba/) · [Telegram](https://t.me/pietromezza) · [Email](mailto:pietromezza@gmail.com)

## Tre app Android dove il colore è un dato

<p><a href="https://pietromezzaroba.github.io/aerei-radar/"><img src="img/aerei-radar.png" alt="Aerei Radar: gli aerei di prova sulla mappa, colorati per quota" width="33.3%"></a><a href="https://pietromezzaroba.github.io/sintonia-sdr/"><img src="img/sintonia-sdr.png" alt="Sintonia SDR: 144,800 MHz, un segnale APRS di prova" width="33.3%"></a><a href="https://pietromezzaroba.github.io/volo-cockpit/"><img src="img/volo-cockpit.png" alt="Volo Cockpit: 11.278 metri in crociera" width="33.3%"></a></p>

- **[Aerei Radar](https://pietromezzaroba.github.io/aerei-radar/)**: Attacchi una chiavetta RTL-SDR alla USB-C e gli aerei ADS-B compaiono sulla mappa, anche senza rete. Il colore è la quota. [Codice](https://github.com/PietroMezzaroba/aerei-radar), [APK](https://github.com/PietroMezzaroba/aerei-radar/releases/latest)
- **[Sintonia SDR](https://pietromezzaroba.github.io/sintonia-sdr/)**: Spettro, cascata, 19 decoder (ACARS, AIS, APRS, FT8, RDS, SSTV…) e uno scanner che dice chi trasmette. Il colore è la forza del segnale. Basata su RF Analyzer, decoder in Rust. [Codice](https://github.com/PietroMezzaroba/sintonia-sdr), [APK](https://github.com/PietroMezzaroba/sintonia-sdr/releases/latest)
- **[Volo Cockpit](https://pietromezzaroba.github.io/volo-cockpit/)**: Quota, fasi del volo, cabina, satelliti e cosa c'è sotto, coi sensori del telefono. Arancio vicino a terra, viola in crociera. Motore in Rust. [Codice](https://github.com/PietroMezzaroba/volo-cockpit), [APK](https://github.com/PietroMezzaroba/volo-cockpit/releases/latest)

Le pagine si toccano: scegli un aereo, trascina il volo, gira la sintonia.

## E-paper

<table>
  <tr>
    <td width="30%" valign="top">
      <a href="https://github.com/PietroMezzaroba/inkling"><img src="https://raw.githubusercontent.com/PietroMezzaroba/inkling/main/docs/screenshots/01-home-command-center.png" alt="Inkling: la schermata Home sull'e-reader Xteink X3" width="100%"></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/PietroMezzaroba/inkling">Inkling</a></h3>
      Firmware alternativo per l'e-reader Xteink X3 (ESP32-C3, schermo e-ink 792×528): libreria, lettura con Bionic Reading e modalità notte, un animaletto che cresce con le pagine lette, Wi-Fi e aggiornamenti OTA. C++ con PlatformIO.
    </td>
  </tr>
</table>

## Altro

- **[FantaAoE](https://github.com/PietroMezzaroba/fantaaoe)**: il sito del FantaAge, torneo della community italiana di Age of Empires II, con capitani e asta dal vivo. Vue.
- **[SAP CPI iFlow](https://github.com/PietroMezzaroba/sap-cpi-iflow)**: schemi e script Groovy per SAP Cloud Integration, con file XML da centinaia di MB letti a memoria costante. Il mio lavoro di tutti i giorni.
- **[Meshtastic su XIAO ESP32-C6 + SX1262](https://github.com/PietroMezzaroba/meshtastic-xiao-esp32c6-sx1262)**: pinout e configurazione per un nodo LoRa mesh fatto in casa.
