This is a list of features (future) included in react-geo.

Checked features are already included (with reference to #PullRequest and **Version**).
<br>Unchecked features are not yet included. PullRequests welcome.

### Components (last updated for v8.1.0)

- Button
  - [x] SimpleButton [#1](https://github.com/terrestris/react-geo/pull/1)
  - [x] ToggleButton [#1](https://github.com/terrestris/react-geo/pull/1)
  - [x] ToggleGroup [#1](https://github.com/terrestris/react-geo/pull/1)
  - [x] MeasureButton [#254](https://github.com/terrestris/react-geo/pull/254) **v1.3.0**
  - [x] DigitzeButton [#377](https://github.com/terrestris/react-geo/pull/377) **v2.0.0**
  - [x] UploadButton [#439](https://github.com/terrestris/react-geo/pull/439) **v5.1.0**
  - [x] ZoomButton
    - [x] ~~ZoomInButton [#507](https://github.com/terrestris/react-geo/pull/507) **v6.0.0**~~
    - [x] ~~ZoomOutButton [#508](https://github.com/terrestris/react-geo/pull/508) **v6.0.0**~~
  - [X] ZoomToExtentButton [#513](https://github.com/terrestris/react-geo/pull/513) **v6.0.0**
  - [x] GeoLocationButton [#505](https://github.com/terrestris/react-geo/pull/505) **v6.0.0**
- CircleMenu
  - [x] CircleMenu #218 **v1.1.0**
- Field
  - [x] NominatimSearch [#93](https://github.com/terrestris/react-geo/pull/93) 
  - [x] ScaleCombo [#15](https://github.com/terrestris/react-geo/pull/15) 
  - [x] CoordinateReferenceSystemCombo [#244](https://github.com/terrestris/react-geo/pull/244) **v1.2.0**
  - [ ] LayerSelectField / LayerSelectCombo
  - ~~[ ] HoverTemplateField --> https://ant.design/components/mention/~~
  - [ ] RemoteSelectField (AutoComplete with remote data source -> url as Prop …)
  - [x] WFSSearchField (Maybe composoable with NominatimSearch) [#563](https://github.com/terrestris/react-geo/pull/563) **v7.0.0**
- Grid 
  - [x] PropertyGrid [#208](https://github.com/terrestris/react-geo/pull/208) (renamed in [#391](https://github.com/terrestris/react-geo/pull/391))
  - [x] FeatureGrid [#391](https://github.com/terrestris/react-geo/pull/391) **v3.0.0**
  - [x] AgFeatureGrid [#588](https://github.com/terrestris/react-geo/pull/588) **v8.1.0**
  - [ ] RemoteGrid (Grid with remote data source -> url as Prop …)
- LayerTree
  - [x] LayerTree [#30](https://github.com/terrestris/react-geo/pull/30) 
  - [x] LayerTreeNode --> should be moved to `LayerTree` folder (see CircleMenuItem) [#30](https://github.com/terrestris/react-geo/pull/30)
- Legend
  - [x] Legend [#55](https://github.com/terrestris/react-geo/pull/55) 
- LayerPreview
  - [ ] LayerPreviewImage --> bismap
- LoadingMask
  - ~~[ ] LoadingMask --> bismap~~
- Map
  - [x] FloatingMapLogo [#15](https://github.com/terrestris/react-geo/pull/15) 
  - [x] MapComponent [#195](https://github.com/terrestris/react-geo/pull/195)
    - [x] Drag & Drop Support --> see HOCs
  - [ ] FeatureInfoPopup
- Panel
  - [x] Panel [#30](https://github.com/terrestris/react-geo/pull/30) 
  - [x] Titlebar [#30](https://github.com/terrestris/react-geo/pull/30) 
- Slider
  - [x] LayerTransparencySlider [#68](https://github.com/terrestris/react-geo/pull/68) 
  - [x] WMS-T Slider [#314](https://github.com/terrestris/react-geo/pull/314) **v1.5.0**
    - Example is missing
  - [x] MultipleLayerSlider (FadeIn/FadeOut) [#510](https://github.com/terrestris/react-geo/pull/510) **v6.0.0**
- Toolbar
  - [x] Toolbar [#10](https://github.com/terrestris/react-geo/pull/10) 
  - [x] HotizontalToolbar (via. Toolbar property) #10 
  - [x] VerticalToolbar (via. Toolbar property) #10 
- Userchip
  - [x] Userchip [#4](https://github.com/terrestris/react-geo/pull/4) 
- LayerTree
  - [x] LayerTree [#30](https://github.com/terrestris/react-geo/pull/30)
- Window
  - [x] Window [#289](https://github.com/terrestris/react-geo/pull/289)  **v1.4.0**

### Container
- [ ] CoordinateTransformationPanel
- AddLayer-Components
  - [x] AddWMS-Components [#267](https://github.com/terrestris/react-geo/pull/267) **v1.4.0**
  - [ ] AddWFS-Components

### Utils

- [x] Csrf [#2](https://github.com/terrestris/react-geo/pull/2)
- [x] AnimateUtil [#377](https://github.com/terrestris/react-geo/pull/377) 
- [x] CapabilitiesUtil [#267](https://github.com/terrestris/react-geo/pull/267)
- [ ] DigitizingUtil (WFS-T tools for drawing/digitizing tools)
- [x] GeometryUtil [#463](https://github.com/terrestris/react-geo/pull/463) **v5.3.0**
- [x] FeatureUtil [#30](https://github.com/terrestris/react-geo/pull/30)
- [x] MapUtil [#12](https://github.com/terrestris/react-geo/pull/12) 
- [x] ObjectUtil [#9](https://github.com/terrestris/react-geo/pull/9)
- [x] ProjectionUtil [#244](https://github.com/terrestris/react-geo/pull/244)
- [x] StringUtill [#30](https://github.com/terrestris/react-geo/pull/30) 
- [x] UndoUtil [#11](https://github.com/terrestris/react-geo/pull/11)
- [x] UrlUtil [#42](https://github.com/terrestris/react-geo/pull/42) 
- [ ] WfsUtil #567 ?
- [x] Logger [#2](https://github.com/terrestris/react-geo/pull/2)

### HOCs

- [x] VisibleComponent [#14](https://github.com/terrestris/react-geo/pull/14) 
- [x] MapProvider [#195](https://github.com/terrestris/react-geo/pull/195)
- [x] DropTargetMap [#509](https://github.com/terrestris/react-geo/pull/509) **v6.0.0**
- [ ] Classname #568 ?