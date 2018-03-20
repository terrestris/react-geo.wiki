This is a list of features (future) included in react-geo.

Checked features are allready included (with reference to #PullRequest and **Version**).
<br>Unchecked features are not yet included. PullRequest wellcome.

### Components (last updated for v5.6.2)

- Button
  - [x] SimpleButton #1
  - [x] ToggleButton #1 
  - [x] ToggleGroup #1 
  - [x] MeasureButton #254 **v1.3.0**
  - [x] DigitzeButton #377 **v2.0.0**
  - [x] UploadButton #439 **v5.1.0**
  - [ ] ZoomInButton 
    - NB & AB
  - [ ] ZoomOutButton
    - NB & AB
  - [ ] ZoomToExtentButton
    - NB & AB
  - [ ] GeoLocationButton [#505](https://github.com/terrestris/react-geo/pull/505)
- CircleMenu
  - [x] CircleMenu #218 **v1.1.0**
- Field
  - [x] NominatimSearch #93 
  - [x] ScaleCombo #15 
  - [x] CoordinateReferenceSystemCombo #244 **v1.2.0**
  - [ ] LayerSelectField / LayerSelectCombo
    - KV
  - ~~[ ] HoverTemplateField --> https://ant.design/components/mention/~~
  - [ ] RemoteSelectField (AutoComplete with remote data source -> url as Prop …)
  - [ ] WFSSearchField (Maybe composoable with NominatimSearch)
- Grid 
  - [x] PropertyGrid #208 (renamed in #391)
  - [x] FeatureGrid #391 **v3.0.0**
  - [ ] RemoteGrid (Grid with remote data source -> url as Prop …)
- LayerTree
  - [x] LayerTree #30 
  - [x] LayerTreeNode --> should be moved to `LayerTree` folder (see CircleMenuItem) #30 
- Legend
  - [x] Legend #55 
- LayerPreview
  - [ ] LayerPreviewImage --> bismap
- LoadingMask
  - ~~[ ] LoadingMask --> bismap~~
- Map
  - [x] FloatingMapLogo #15 
  - [x] MapComponent #195 
    - [ ] Drag & Drop Support
      - AS
  - [ ] FeatureInfoPopup
- Panel
  - [x] Panel #30 
  - [x] Titlebar #30 
- Slider
  - [x] LayerTransparencySlider #68 
  - [x] WMS-T Slider #314 **v1.5.0**
    - Example is missing
  - [ ] MultipleLayerSlider (FadeIn/FadeOut)
    - JW
- Toolbar
  - [x] Toolbar #10 
  - [x] HotizontalToolbar (via. Toolbar property) #10 
  - [x] VerticalToolbar (via. Toolbar property) #10 
- Userchip
  - [x] Userchip #4 
- LayerTree
  - [x] LayerTree #30
- Window
  - [x] Window #289  **v1.4.0**

### Container
- [ ] CoordinateTransformationPanel
- AddLayer-Components
  - [x] AddWMS-Components #267 **v1.4.0**
  - [ ] AddWFS-Components

### Utils

- [x] Csrf #2
- [x] AnimateUtil #377 
- [x] CapabilitiesUtil #267
- [ ] DigitizingUtil (WFS-T tools for drawing/digitizing tools)
- [x] GeometryUtil #463 **v5.3.0**
- [x] FeatureUtil #30 
- [x] MapUtil #12 
- [x] ObjectUtil #9
- [x] ProjectionUtil #244
- [x] StringUtill #30 
- [x] UndoUtil #11
- [x] UrlUtil #42 
- [x] Logger #2

### HOCs

- [x] VisibleComponent #14 
- [x] MapProvider #195 