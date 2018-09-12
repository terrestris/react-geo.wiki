## ol 5 migration snippets

This file contains some snippets for migrating code from `ol` v4 to v5 or `react-geo` v9 to v10.


### Event Conditions
ol4:
```javascript
import OlEventsCondition from 'ol/events/condition';
```
ol5:
```javascript
import {
  pointerMove as pointerMoveCondition,
  click as ClickCondition
} from 'ol/events/condition';
```


### Proj4
ol4:
```javascript
import proj4 from 'proj4';
import OlProj from 'ol/proj';

someFunc() {
  OlProj.setProj4(proj4);
}
```
ol5:
```javascript
import proj4 from 'proj4';
import {
  register as registerProj4
} from 'ol/proj/proj4';

someFunc() {
  registerProj4(proj4);
}
```


### OlProjection
ol4:
```javascript
import OlProjection from 'ol/proj'

someFunc() {
  OlProjection.get(projection);
}
```
ol5:
```javascript
import {
  get as OlGetProjection
} from 'ol/proj';


someFunc() {
  OlGetProjection(projection);
}
```


### Renderer
ol4:
```javascript
someFunc() {
  return olEvt.target.getRenderer().getType().toLowerCase() !== 'canvas';
}
```
ol5:
```javascript
import OlCanvasMapRenderer from 'ol/renderer/canvas/Map';
someFunc() {
  return !(olEvt.target.getRenderer() instanceof OlCanvasMapRenderer);
}
```

### Default Controls
ol4:
```javascript
import OlControl from 'ol/control';
someFunc() {
  return OlControl.defaults;
}
```
ol5:
```javascript
import {
  defaults as OlDefaultControls
} from 'ol/control';

someFunc() {
  return OlDefaultControls;
}
```

### OlCoordinate
ol4:
```javascript
import OlCoordinate from 'ol/coordinate';

someFunc() {
  return OlCoordinate.createStringXY(2);
}

```
ol5:
```javascript
import {createStringXY} from 'ol/coordinate';

someFunc() {
  return createStringXY(2);
}
```

### getAttributions()

- `getAttributions()` now returns a function instead of an array ([code here](https://github.com/openlayers/openlayers/blob/f825a08bcf7d903a9f482b33c0d6976196443bb0/src/ol/source/Source.js#L117))

- `getHTML()` is not working at the moment, see https://github.com/openlayers/openlayers/commit/1d5c7469747308b6b6c2b86c2d69a5b247fba76d

ol4:
```javascript
const layerSource = layer.getSource();

someFunc() {
  return layerSource.getAttributions()[0].getHTML();
}
```
ol5:
```javascript
const layerSource = layer.getSource();

someFunc() {
  return layerSource.getAttributions()()[0];
}
```



