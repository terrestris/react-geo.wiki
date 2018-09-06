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

