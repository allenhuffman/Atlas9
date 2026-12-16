# WebApp — Atlas9 mobile fan guide

The Atlas9 mobile web apps (fan-made guides to the Atlas9 immersive
experience in Kansas City, KS):

- **FieldGuide/** — the spreadsheet version. Data generated from the "Atlas9 Data"
  Google spreadsheet (sheet-driven builders). Version 1.17.20. Live at
  https://parkhopping.com/a9/
- **Wayfinder/** — the wayfinding-only app ("Unofficial Atlas9
  Wayfinder"). One self-contained `index.html` (data embedded) plus its
  build source (`index.html.template`, `build.py`, `rooms.json`,
  `test_routing.js`). The Via notes come from the Atlas9 Data sheet's
  Door column. Live at https://parkhopping.com/a9nav/

FieldGuide is the current, sheet-driven app. Both are static files (one
`index.html` plus JSON data files); the apps run entirely in the browser and
keep all user data (checkmarks, profile) on the device.

## Photos

The `photos/` folder is in this repo alongside the code.
`FieldGuide/photos/` holds the 14 people photos (7 people plus their 7
`-doc` variants: agent00, arthur, blair, burny, casper, frank, melissa),
plus the 11 phone photos
(`ContainmentZone-phone.jpg`, `FACADEFieldLab-phone.jpg`,
`FilmStorage-phone.jpg`, `ManagersOffice-phone.jpg`,
`PowerSupply-phone.jpg`, `ProjectionRoom-phone.jpg`,
`Prototyzer-phone.jpg`, `ScavengersDen-phone.jpg`,
`Speakereasy-phone.jpg`, `SpliceBrosPizza-phone.jpg`,
`VERA-phone.jpg`).
