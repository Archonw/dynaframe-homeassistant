# Dynaframe for Home Assistant

[![hacs_badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz/)
[![Validate](https://github.com/Archonw/dynaframe-homeassistant/actions/workflows/validate.yml/badge.svg)](https://github.com/Archonw/dynaframe-homeassistant/actions/workflows/validate.yml)

Local control of [Dynaframe™](https://geek-toolkit.com/) digital picture frames from Home Assistant –
including automatic discovery and a dashboard card. No MQTT broker and no cloud needed.

*Deutsche Beschreibung weiter unten.*

## Features

- **Automatic discovery** via mDNS, DHCP and the frames themselves (frames know each other),
  plus a network scan when you add the integration manually
- Optional **auto-add**: newly found frames are set up without confirmation
- **Media player** per frame: play/pause/stop, next/previous, display on/off, volume, mute,
  playlist selection, shuffle and a live preview image
- **Settings**: transition effect (all 43 effects) and transition duration, slide duration,
  video audio, overlays and default overlay
- **Diagnostics**: sync role, memory and storage usage, version, update available
- **Metadata** of the current image (title, author, date taken, camera, keywords, tags …)
- **Reboot** button
- **NFC tags**: tags scanned on a frame's NFC reader show up as Home Assistant tags
- **Dashboard card** that ships with the integration – nothing to add under *Resources*
- **Store downloads card** for your own DynaFrame Pro store on GitHub: total, downloads per pack and per day

## Installation

### HACS (recommended)

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Archonw&repository=dynaframe-homeassistant&category=integration)

1. Open **HACS**, search for **Dynaframe** and download it (or use the button above)
2. Restart Home Assistant
3. Frames on your network show up under *Settings → Devices & services → Discovered*.
   You can also add them via **Add integration → Dynaframe**, which scans your network.

If Dynaframe does not show up in the HACS search (e.g. an older HACS version), add it as a
custom repository: HACS → ⋮ → **Custom repositories** →
`https://github.com/Archonw/dynaframe-homeassistant`, type **Integration**, then continue with step 1.

### Manual

Copy `custom_components/dynaframe` into the `custom_components` folder of your
Home Assistant configuration and restart.

## Frames with DynaFrame's own login (HTTPS)

Since DynaFrame 2026.11.14 the frame can protect its web page with its own login
and HTTPS. Then the frame only answers with an API key over HTTPS:

1. In DynaFrame's settings, under **API keys**, create a **Full REST API Key**
   (a Playback key is not enough for settings, transitions and reboot).
2. In Home Assistant open the frame → **Configure**, enter the key and tick
   **Use HTTPS** (and **Trust the frame's current certificate** if the frame was
   set up over http before).

From 1.5.0 the integration talks to the frame's Engine API (`/engine-proxy/...`),
which works with and without the login. The preview picture comes from the web
page itself and stays empty while DynaFrame's login is on, because DynaFrame does
not accept API keys there. Frames with the login are not found by the network
scan; add them by hand with their address and the key.

## Frames with Web Login

If the frame is protected by the older **Web Login** plugin, create an API key on the
plugin page and enter it when adding the frame (or later under **Configure**).
Tick **Use HTTPS** so the key never travels in plain text: the integration
remembers the frame's own certificate on first contact and refuses any other
one afterwards. If the frame gets a new certificate (for example after an
update), Home Assistant stops the connection and shows a repair notification
with the old and new fingerprint; confirm it to trust the new certificate.
Tick **Trust a new certificate automatically next time** (there or in the
options) to have the integration re-pin it by itself, as long as the same frame
(same frame ID) answers behind the new certificate. You can still renew it by
hand with **Trust the frame's current certificate** in the options.

## Dashboard card

Edit a dashboard → **Add card** → search for **Dynaframe**, or use YAML:

```yaml
type: custom:dynaframe-card
title: Picture frames      # optional
entities:                  # optional – defaults to all Dynaframes
  - media_player.dynaframe_living_room
show_preview: true         # optional
```

With several frames the card shows one tab per frame. The **Settings** section folds out
and contains transitions, slide duration, video audio, mute, overlays, system info and reboot.

## Store downloads card

If you publish your own DynaFrame Pro store as GitHub releases (one release per pack version),
a second card that ships with the integration shows how often your packs were downloaded:
the total, a table of all packs sorted by downloads, and a bar chart of downloads per day.

Edit a dashboard → **Add card** → search for **Dynaframe Store-Downloads** and enter your
store's repository (`owner/repo`), or use YAML:

```yaml
type: custom:dynaframe-store-card
title: Store downloads                     # optional
repo: your-name/your-store                # required
entity: sensor.store_downloads_total       # optional, for the daily chart
days: 30                                   # optional
```

Total and table are read directly from the public GitHub releases API by the browser (no login,
cached for an hour, all releases are counted). New packs appear automatically. Releases are
grouped into packs by their tag without the version (`playlist-button-1.6.3` → `playlist-button`).

GitHub only reports running totals, so the **per-day chart** needs Home Assistant to record the
total over time. Add this sensor to `configuration.yaml` (or a package), replace
`your-name/your-store` with your repository, restart once and pick the sensor in the card:

```yaml
rest:
  - resource: https://api.github.com/repos/your-name/your-store/releases?per_page=100
    scan_interval: 3600
    headers:
      Accept: application/vnd.github+json
      User-Agent: HomeAssistant-DynaFrame-Store
    sensor:
      - name: Store downloads total
        unique_id: dynaframe_store_downloads_total
        icon: mdi:download
        unit_of_measurement: Downloads
        state_class: total_increasing
        value_template: "{{ value_json | map(attribute='assets') | sum(start=[]) | map(attribute='download_count') | sum }}"
```

The first bars appear after Home Assistant has written its hourly statistics. The sensor reads
the newest 100 releases; the card itself counts all of them.

**Countries (optional).** If your store's `download_url`s go through a small download counter
that records the country of each download (for example the Cloudflare Worker in
[`tools/download-counter`](https://github.com/Archonw/Jans-DynaframePro-Store/tree/main/tools/download-counter)
of Jan's store), add its `stats.json` address:

```yaml
counter: https://your-counter.example.workers.dev/stats.json
```

The card then shows the top countries under the total and a **Countries** column next to each
pack (top 3 with flags, all countries on hover). The counter must allow cross-origin requests
(`Access-Control-Allow-Origin`) and needs pack ids that match the release tags.

## Options

*Settings → Devices & services → Dynaframe → Configure*

| Option | Description |
| --- | --- |
| Add newly discovered frames automatically | Every Dynaframe found on the network is set up without confirmation. Deleted frames are moved to *Ignored* so they do not come back. Applies to all frames. |

## Matching theme

Want your dashboard to look like the Dynaframe web UI? Install the **Dynaframe** theme from
[Archonw Themes](https://github.com/Archonw/ha-themes) (HACS → Custom repositories, type
**Theme**).

## Notes

- The integration uses the frame's local web API (port 80) and polls every 10 seconds.
- Restarting only the Dynaframe app, shutting the device down and changing the sync role
  are not included.
- **NFC:** As soon as an NFC reader is registered on a frame (DynaFrame → NFC), the
  integration asks that frame once a second for a new scan – frames without a reader are not
  asked. Every scan is passed on as a Home Assistant tag scan: the tag appears under
  *Settings → Tags*, and automations use the trigger **Tag → Tag scanned** (optionally only for
  this frame). A newly registered reader is picked up within 5 minutes or after reloading the
  integration; scans made while Home Assistant was down are not replayed.
- File paths and stream URLs of the current item are intentionally not exposed, as stream
  URLs can contain camera credentials.
- If the card does not appear in the Companion app after an update, reset the app's
  frontend cache.

---

## Deutsch

Lokale Steuerung von Dynaframe™-Bilderrahmen in Home Assistant – mit automatischer Erkennung
und eigener Dashboard-Karte, ohne MQTT und ohne Cloud.

**Installation:** In HACS nach **Dynaframe** suchen und herunterladen, Home Assistant neu
starten. Gefundene Frames erscheinen unter *Einstellungen → Geräte & Dienste → Entdeckt*.
Falls Dynaframe in der HACS-Suche nicht auftaucht: HACS → ⋮ → *Benutzerdefinierte Repositories* →
`https://github.com/Archonw/dynaframe-homeassistant` als **Integration** hinzufügen.

**Karte:** Dashboard bearbeiten → *Karte hinzufügen* → „Dynaframe“. Unter dem
Lautstärkeregler klappt das Menü **Einstellungen** auf (Überblendung, Anzeigedauer,
Video-Ton, Stumm, Overlays, Systeminfos, Neustart).

**Store-Downloads-Karte:** Für alle, die einen eigenen DynaFrame-Pro-Store als GitHub-Releases
veröffentlichen. Dashboard bearbeiten → *Karte hinzufügen* → „Dynaframe Store-Downloads“ und das
eigene Repo (`name/repo`) eintragen. Zeigt die Gesamtzahl, eine nach Downloads sortierte Tabelle
aller Packs (neue Packs erscheinen von selbst) und „Downloads pro Tag“. Für das Tagesdiagramm
braucht Home Assistant einen Sensor mit den Gesamt-Downloads (YAML siehe
[oben](#store-downloads-card)), weil GitHub nur Gesamtzahlen liefert. Mit der Option `counter` (Adresse der
`stats.json` eines Download-Zählers) zeigt die Karte zusätzlich, aus welchen Ländern die Downloads kommen.

**Passendes Theme:** Das Theme „Dynaframe“ aus [Archonw Themes](https://github.com/Archonw/ha-themes) lässt dein Dashboard wie die Dynaframe-Oberfläche aussehen.

**NFC-Tags:** Ist an einem Frame ein NFC-Reader registriert (DynaFrame → NFC), fragt die
Integration diesen Frame jede Sekunde nach einem neuen Scan, Frames ohne Reader werden nicht
gefragt. Jeder Scan wird zu einem normalen Home-Assistant-Tag: Er erscheint unter
*Einstellungen → Tags*, und Automationen nutzen den Auslöser **Tag → Tag gescannt** (auf Wunsch
nur für diesen Frame). So lassen sich mit einem Reader am Frame beliebige Automationen auslösen,
zum Beispiel alle Frames an- oder ausschalten.

**Automatisch hinzufügen:** In den Optionen der Integration lässt sich einschalten, dass neu
gefundene Frames ohne Bestätigung eingerichtet werden.

## Authors

- **Jan** ([@Archonw](https://github.com/Archonw)) – idea, testing and maintenance
- **Claude** (AI assistant by [Anthropic](https://www.anthropic.com), via
  [Claude Code](https://claude.com/claude-code)) – design and implementation of the
  integration and the dashboard card

*Autoren: Jan (Idee, Tests, Pflege) und Claude, der KI-Assistent von Anthropic
(Entwurf und Umsetzung von Integration und Karte).*

## License

[MIT](LICENSE) – not affiliated with or endorsed by Dynaframe™.

## Releasing

Raise `version` in `custom_components/dynaframe/manifest.json` and merge to `main`.
The **Release** workflow then creates the release `vX.Y.Z` (with notes from the merged
pull requests), and HACS offers the update.
