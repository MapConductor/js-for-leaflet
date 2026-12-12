# @mapconductor/js-for-leaflet

The framework-independent half of the MapConductor Leaflet provider:
controller, marker/vector controllers, raster layers, designs and view state. UI bindings add only a map view on top:
`@mapconductor/vue-for-leaflet` today, `react-for-leaflet` later (see `../VUE_PORT.md`).

Moved out of react-for-leaflet without behaviour changes (only `index.ts` and
the view-state file, which lost its React hook, differ). Until react-for-leaflet is
switched over, the same code exists in both places: fix bugs in both.

Apps do not install this directly; it comes with the binding package.

```shell
npm run build   # tsup + style.css (Leaflet's CSS and images)
npm test        # 4 node:test cases, no DOM needed
```
