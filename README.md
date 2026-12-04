# SimTuti – Meesters van het Water

Een educatieve, isometrische browsergame over de geschiedenis van het waterbeheer in het Land van Maas en Waal. Ontdek hoe mensen door de eeuwen heen het water leren beheersen, van de middeleeuwen via het wind- en stoomtijdperk tot de elektrificatie.

Het project is geïnspireerd door het waterstaatkundige erfgoed en Stoomgemaal De Tuut in Appeltern. Historische landschappen en gebouwen worden waar nodig vereenvoudigd of gereconstrueerd voor de speelbaarheid.

## Spelen en ontwikkelen

De huidige uitgangsversie is **v055** (4 december 2026).

### Wijzigingen v055

- Mariakapel Bergharen: houten omheining rondom de kapel met toegang.
- Batenburg: volledige slotgracht, oevers en ophaalbrug gereserveerd; strengere grondvlakcontrole voor alle gebouwen.
- Maas en Waal: meer zichtbare golfjes in de bestaande stroomrichting.
- Rendering: gecachte kapelafbeelding, gebundelde golfanimatie, lagere resolutie voor de effectenlaag op hoge-DPI-schermen en geen actieve golfanimatie in verborgen tabbladen.

- [index.html](index.html): de huidige browsergame.
- [AGENTS.md](AGENTS.md): permanente ontwikkelrichtlijnen voor Codex en andere bijdragers.
- [LICENSE](LICENSE): licentievoorwaarden.

Download of clone de repository en open `index.html` in een moderne browser. Voor lokaal testen via HTTP kun je vanuit de repository bijvoorbeeld `python3 -m http.server 8000` uitvoeren en http://localhost:8000 openen.

## Ontwikkelrichting

- Historisch herkenbaar landschap, nederzettingen, waterwegen en bouwwerken.
- Waterbeheer door de verschillende technologische tijdperken.
- Goede grafische prestaties en bediening op desktop, tablet en smartphone.
- Een consistente visuele identiteit, toegankelijke bediening en educatieve gameplay.

Dit is een project in ontwikkeling; deze richting beschrijft ook functies die nog niet noodzakelijk in de huidige versie beschikbaar zijn.

## Bijdragen

Niet-commerciële experimenten, forks, verbeteringen en bijdragen zijn welkom binnen de voorwaarden van de licentie. Gebruik voor grotere wijzigingen een afzonderlijke branch en pull request. Beschrijf wijzigingen, testresultaten en eventuele historische aannames. Lees eerst [AGENTS.md](AGENTS.md).

## Licentie

De eigen software van SimTuti wordt beschikbaar gesteld onder de **PolyForm Noncommercial License 1.0.0** (SPDX: `PolyForm-Noncommercial-1.0.0`). De broncode mag worden bestudeerd, aangepast en verspreid binnen de toegestane doeleinden van de licentie. Gebruik buiten die doeleinden vereist afzonderlijke toestemming van de rechthebbende. De volledige voorwaarden, inclusief uitzonderingen voor bepaalde organisaties, staan in [LICENSE](LICENSE).

Dit is source-available software, geen OSI-goedgekeurde open-sourcelicentie. Rechten op eventuele materialen van derden, merken en logo's worden niet automatisch verleend; respecteer hun afzonderlijke voorwaarden.

Meer informatie over het erfgoed: https://www.stoomgemaaldetuut.nl/
