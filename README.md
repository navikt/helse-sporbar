# Sporbar

![Bygg og deploy](https://github.com/navikt/helse-sporbar/workflows/Bygg%20og%20deploy/badge.svg)

Gjør hendelser fra Spleis om til meldinger om vedtak, utbetalinger og status på behandlinger, og deler dem med andre team.

## Hva appen gjør

- **Vedtak:** Når Spleis har fattet eller annullert et vedtak, sender appen en melding på `tbd.vedtak`. Vedtaket blir beriket med blant annet hvilke søknader og inntektsmeldinger det bygger på, opplysninger om forsikring og graderte andre ytelser.
- **Utbetalinger:** Når Spleis har utbetalt, laget en utbetaling uten beløp eller annullert en utbetaling, sender appen en melding på `tbd.utbetaling`.
- **Status i Speil:** Appen sender status på behandlingene til `tbd.sis`, slik at Team Flex og Team Helsearbeidsgiver (HAG) kan vise hvor langt saken har kommet. Noen av vedtakene går også hit, i et eget format for HAG.

## Integrasjoner

- **Mottar** hendelser fra Spleis på rapiden.
- **Henter** fødselsnummer og aktør-id fra Speed, søknader og inntektsmeldinger fra Spedisjon, behandlingen fra Spleis (`spleis-api`), forsikringsopplysninger fra sp-forsikring og graderte andre ytelser fra sp-andre-ytelser.
- **Sender** på topicene `tbd.vedtak`, `tbd.utbetaling` og `tbd.sis`. Topicene er definert i [`.nais/`](.nais), og der står det også hvilke apper som har lesetilgang. Blant dem er Spøkelse, `spinnsyn-backend` (Flex) og datavarehuset.

Denne appen må ikke forveksles med [spre-sykmeldt](https://github.com/navikt/helse-spre/tree/main/sykmeldt).

## Tilgang til topicene

For å få tilgang til å lese fra topicene kan man henvende seg til Team SAS, for eksempel via #sykepenger-værsågod på
Slack. Vi trenger et applikasjonsnavn og et teamnavn i Azure AD, sammen med en begrunnelse om hvorfor dere trenger
tilgangen.

Informasjon om sykepenger må eventuelt sammenstilles fra `tbd.vedtak` og `tbd.utbetaling`. Her er en beskrivelse av innholdet i
meldingene:

### Format på meldingene

`OBS:` Om det nylig er gjort endringer på skjemaet kan det ta noen minutter før det oppdaterer seg på linkene ettersom Github cacher `raw`-domenet. Om man laster skjemaet fra commit hash forcer en oppdatert versjon. Tilsvarende kan man gjøre om man faktisk ønsker å se en eldre versjon av meldingen.

#### tbd.vedtak

JSON Schema for vedtak ([view](https://json-schema.app/view/%23?url=https%3A%2F%2Fraw.githubusercontent.com%2Fnavikt%2Fhelse-sporbar%2Fmain%2Fsrc%2Ftest%2Fresources%2Fjson-schema%2Ftbd.vedtak__fattet.json) | [raw](src/test/resources/json-schema/tbd.vedtak__fattet.json))

JSON Schema for annullert vedtak ([raw](src/test/resources/json-schema/tbd.vedtak__annullert.json))

#### tbd.utbetaling

JSON Schema for utbetaling ([view](https://json-schema.app/view/%23?url=https%3A%2F%2Fraw.githubusercontent.com%2Fnavikt%2Fhelse-sporbar%2Fmain%2Fsrc%2Ftest%2Fresources%2Fjson-schema%2Ftbd.utbetaling.json) | [raw](src/test/resources/json-schema/tbd.utbetaling.json))

JSON Schema for annullering ([view](https://json-schema.app/view/%23?url=https%3A%2F%2Fraw.githubusercontent.com%2Fnavikt%2Fhelse-sporbar%2Fmain%2Fsrc%2Ftest%2Fresources%2Fjson-schema%2Ftbd.utbetaling__annullering.json) | [raw](src/test/resources/json-schema/tbd.utbetaling__annullering.json))

## Oppgradering av gradle wrapper
Finn nyeste versjon av gradle her: https://gradle.org/releases/

```./gradlew wrapper --gradle-version $gradleVersjon```

# Henvendelser

Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

## For NAV-ansatte

Interne henvendelser kan sendes via Slack i kanalen #sykepenger-værsågod
