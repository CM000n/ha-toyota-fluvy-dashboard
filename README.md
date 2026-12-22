# ha-toyota-fluvy-dashboard

A car dashboard view for Home Assistant that visualises a Toyota with the
[ha_toyota](https://github.com/pytoyoda/ha_toyota) integration, built with
[Fluvy](https://github.com/acosta290/fluvy) cards and the
[HTML Jinja2 Template card](https://github.com/PiotrMachowski/Home-Assistant-Lovelace-HTML-Jinja2-Template-card).

It was built for a Toyota Corolla Touring Sports Hybrid, but everything is driven by
the standard `ha_toyota` entities and should work for other Toyota models.

![Desktop screenshot](docs/dashboard-desktop.png)

The map in the screenshot is synthetic. It was drawn for this repository and does not
show a real location.

## What you get

| Card | Content |
| --- | --- |
| Location | Fluvy vehicle card showing only the map (device tracker) |
| Status | Doors, hood, windows and locks: top-down car with colour state plus four summary chips |
| Vehicle data | Odometer, distance since the last service, next due date, vehicle health |
| Footer | When the car last reported to Toyota |
| Fuel and range | Tank ring with percentage and litres, range, days left at the current usage |
| Driving score | Last trip score with acceleration and braking, hybrid score for day, week, month, year |
| Kilometers per day | Last 30 days as bars (green = electric share) plus a 7-day average line |
| Trip history | Period selector (this/last week, month, year, total), tiles, monthly bars, table, "when do you drive" heatmap, last trips |

The view uses a three column sections layout and collapses to one column on phones.

## Requirements

- Home Assistant with a *sections* dashboard. Tested with 2026.12.2.
- [ha_toyota](https://github.com/pytoyoda/ha_toyota) 4.2.0 or newer. The trip history needs the
  persistent trip storage and the `toyota.get_trip_history` service
  ([pytoyoda/ha_toyota#572](https://github.com/pytoyoda/ha_toyota/pull/572)).
  Run `toyota.fetch_trip_history` once to backfill the history, otherwise the history card stays empty.
- [Fluvy](https://github.com/acosta290/fluvy) 1.30.0 (cards used: heading, stack, vehicle).
- [HTML Jinja2 Template card](https://github.com/PiotrMachowski/Home-Assistant-Lovelace-HTML-Jinja2-Template-card),
  registered as a Lovelace resource.
- Home Assistant packages enabled in `configuration.yaml`, for example
  `homeassistant: packages: !include_dir_named packages`.

## Installation

1. **Install the frontend cards.** Install Fluvy and the HTML Jinja2 Template card
   (for example through HACS) and make sure both are registered as dashboard resources.
2. **Install the package.**
   - Copy [`packages/corolla_trips.yaml`](packages/corolla_trips.yaml) into your packages folder.
   - Replace `YOUR_TOYOTA_DEVICE_ID` with the Home Assistant device id of your Toyota
     (Settings > Devices > your car > the id in the device URL).
   - Adjust the entity ids if yours differ (see the table below).
   - Check the configuration and restart Home Assistant.
3. **Fill the history.** The package creates `input_select.corolla_fahrten_zeitraum` and the sensors
   `sensor.corolla_fahrtenhistorie` plus one sensor per period. They are trigger based and refresh
   every 30 minutes and after each new trip. To fill them right away, fire the event
   `corolla_trips_update` (Developer tools > Events). After the first load it can be necessary to fire it twice.
4. **Add the view.**
   - Open your sections dashboard, then the three dots, then *Raw configuration editor*.
   - Paste the content of [`dashboard/auto-view.yaml`](dashboard/auto-view.yaml) as a new entry under `views:`.
   - Replace `YOUR_TOYOTA_DEVICE_ID` in the vehicle card with the same device id.
5. **Optional.** If you only want single cards, the templates are also available as plain Jinja files in [`cards/`](cards/).
   They are the same content as in the view. Use them with `custom:html-template-card` and `ignore_line_breaks: true`.

## Entities used

The entity ids below come from a German Home Assistant installation of ha_toyota. Names depend on your
language and vehicle name. Do a search and replace across the package, the view and the cards.

| Used for | Entity id in this repo |
| --- | --- |
| Odometer | `sensor.corolla_kilometerzahler` |
| Fuel level | `sensor.corolla_kraftstoffstand` |
| Fuel range | `sensor.corolla_tankreichweite` |
| Statistics (state = km, attributes with speed, duration, hybrid score, fuel) | `sensor.corolla_aktuelle_tagesstatistiken`, `..._wochenstatistiken`, `..._monatsstatistiken`, `..._jahresstatistiken` |
| Last report from the car | `sensor.corolla_status_last_reported_by_car` |
| Doors, hood, trunk | `binary_sensor.corolla_fahrertur`, `..._beifahrertur`, `..._linke_rucksitztur`, `..._rechte_rucksitztur`, `..._kofferraumklappe`, `..._motorhaube` |
| Windows | `binary_sensor.corolla_fenster_fahrertur`, `..._beifahrertur`, `..._linke_rucksitztur`, `..._rechte_rucksitztur` |
| Locks (`on` means unlocked) | `binary_sensor.corolla_verriegelung_fahrertur` and the same suffixes |
| Position and car picture | `device_tracker.corolla_parkposition` |
| Service history | `sensor.aussenbereich_corolla_last_service_detail` |
| Last trip score | `sensor.aussenbereich_corolla_last_trip_score` |
| Warning lights, notifications, health | `sensor.aussenbereich_corolla_warning_lights`, `sensor.aussenbereich_corolla_notifications`, `binary_sensor.aussenbereich_corolla_vehicle_health` |
| Trigger for refresh after a trip | `sensor.aussenbereich_corolla_recent_trips` (attribute `last_trip_label`) |
| Created by the package | `input_select.corolla_fahrten_zeitraum`, `sensor.corolla_fahrtenhistorie`, `sensor.corolla_fahrten_diese_woche`, `..._letzte_woche`, `..._dieser_monat`, `..._letzter_monat`, `..._dieses_jahr`, `..._letztes_jahr` |

## Customising

- **Tank size.** `fuel.j2` sets `{% set cap = 43 %}` (litres). Change it to your tank size.
- **Service intervals.** `vehicle_facts.j2` starts with `{% set cfg = {...} %}`. It defaults to 12 months or
  15,000 km for the service (`MNT`) and the hybrid check (`HSC`). The next due date is estimated from the date
  limit and from the average daily distance of the current year.
- **Vehicle name and subtitle.** The strings "Toyota Corolla Touring Sports" and "Hybrid · Baujahr 2019 · Rot" are plain text
  in `vehicle_facts.j2`, "Tank Corolla Touring Sports" in `fuel.j2`.
- **Language.** All labels are German and written directly into the templates. Translate them as needed.
- **Map height.** The map is two `conditional` cards with different `map_size` (desktop and narrow screens).
  The values are tuned so the three columns have the same height on a desktop.

## Good to know

- The service due calculation only reflects what Toyota reports. If the service history is incomplete,
  the card can show "overdue".
- The history starts when you ran the backfill. Hours since the last service therefore only cover the stored period.
- The templates are server-side Jinja rendered by the HTML Jinja2 Template card. Large template outputs are
  limited by Home Assistant (262,144 characters). The shipped templates stay well below this.
- Tested on desktop and with a 390 px wide viewport on Home Assistant 2026.12.2, Fluvy 1.30.0 and ha_toyota 4.2.0.
  Not tested on other versions or with other vehicles.

## Credits

- Idea and data model: the trip history work by [vladurash](https://github.com/vladurash) in
  [ha_toyota#572](https://github.com/pytoyoda/ha_toyota/pull/572) and the dashboard
  [vladurash/ha_toyota_dashboard](https://github.com/vladurash/ha_toyota_dashboard) that this layout is based on.
- [ha_toyota](https://github.com/pytoyoda/ha_toyota), [Fluvy](https://github.com/acosta290/fluvy) and the
  [HTML Jinja2 Template card](https://github.com/PiotrMachowski/Home-Assistant-Lovelace-HTML-Jinja2-Template-card).

This project is not affiliated with Toyota, Home Assistant or the projects above.

## License

[MIT](LICENSE)
