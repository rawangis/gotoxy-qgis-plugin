# User Guide

This comprehensive guide covers all features and functionality of the GoToXY QGIS Plugin.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Interface Overview](#interface-overview)
3. [Basic Operations](#basic-operations)
4. [Advanced Features](#advanced-features)
5. [Coordinate Systems](#coordinate-systems)
6. [Tips and Tricks](#tips-and-tricks)
7. [Troubleshooting](#troubleshooting)

## Getting Started

### Opening the Plugin
- **Toolbar:** Click the GoToXY icon (crosshair symbol)
- **Menu:** Go to `Plugins` → `Go To XY`
- **Keyboard:** No default shortcut (can be customized in QGIS settings)

### First Use
1. Open the plugin dialog
2. Enter test coordinates: X=0, Y=0
3. Select EPSG:4326 (WGS84)
4. Click "Zoom to Location"
5. The map should center on the intersection of the equator and prime meridian

## Interface Overview

### Main Dialog Sections

#### 1. Coordinate Input
- **X Coordinate:** Enter longitude (for geographic) or easting (for projected)
- **Y Coordinate:** Enter latitude (for geographic) or northing (for projected)
- **Format:** Decimal degrees or meters (depending on CRS)

#### 2. Coordinate Reference System
- **Dropdown:** Select from available CRS options
- **Project CRS:** Uses current project's coordinate system
- **EPSG:4326:** WGS84 geographic coordinates (lat/lon)
- **EPSG:3857:** Web Mercator projected coordinates

#### 3. Layer Selection (Optional)
- **Purpose:** Automatically set CRS based on selected layer
- **Usage:** Select a layer to match its coordinate system
- **Benefit:** Ensures coordinates are interpreted correctly

#### 4. Actions
- **Zoom to Location:** Navigate map to specified coordinates
- **Add Point:** Create a point marker at the location
- **Toggle Point Labels:** Show/hide coordinate labels on points

#### 5. Recent Coordinates
- **History List:** Shows last 10 coordinate entries
- **Quick Access:** Double-click to navigate to previous locations
- **Format:** Displays as "X: value, Y: value (CRS)"

## Basic Operations

### Navigate to Coordinates

1. **Enter Coordinates**
   ```
   X: -118.2437
   Y: 34.0522
   ```

2. **Select CRS**
   - Choose EPSG:4326 for the above example (Los Angeles coordinates)

3. **Zoom to Location**
   - Click "Zoom to Location" button
   - Map will center on the specified point
   - Zoom level will be set to 1:1000 scale

### Add Point Markers

1. **Enter Coordinates** (as above)

2. **Add Point**
   - Click "Add Point" button
   - A red point marker will be created
   - Point is added to "GoToXY Points" layer

3. **View Point Properties**
   - Right-click on point in map
   - Select "Identify Features"
   - View original coordinates and CRS information

### Manage Point Labels

1. **Show Labels**
   - Click "Toggle Point Labels" button
   - Labels appear above points showing coordinates
   - Format: (X.xxxxxx, Y.xxxxxx)

2. **Hide Labels**
   - Click "Toggle Point Labels" again
   - Labels disappear but points remain
   - Button text changes to reflect current state

## Advanced Features

### Coordinate History

**Automatic Tracking:**
- Plugin remembers last 10 coordinate entries
- History persists during QGIS session
- Cleared when QGIS is restarted

**Using History:**
- Double-click any history item
- Coordinates are automatically filled in
- Map zooms to the selected location
- Useful for revisiting previous work areas

### Layer Integration

**Automatic CRS Detection:**
1. Select a layer from the dropdown
2. Plugin automatically sets CRS to match layer
3. Ensures coordinates are interpreted correctly
4. Particularly useful when working with projected data

**Layer Management:**
- "GoToXY Points" layer is created automatically
- Points from different sessions are added to same layer
- Layer can be styled like any other QGIS vector layer
- Supports all standard QGIS layer operations

### Coordinate Transformation

**Automatic Conversion:**
- Plugin handles coordinate transformation automatically
- Input coordinates are converted to project CRS
- Ensures points appear in correct location
- Supports transformation between any supported CRS

**Precision:**
- Coordinates stored with full precision
- Original coordinates preserved in point attributes
- Transformation accuracy depends on CRS definitions

## Coordinate Systems

### EPSG:4326 (WGS84)
**Use Case:** GPS coordinates, global positioning
**Format:** Decimal degrees
**Range:** 
- X (Longitude): -180 to +180
- Y (Latitude): -90 to +90

**Examples:**
```
London: X=-0.1276, Y=51.5074
New York: X=-74.0060, Y=40.7128
Tokyo: X=139.6917, Y=35.6895
```

### EPSG:3857 (Web Mercator)
**Use Case:** Web mapping, Google Maps style
**Format:** Meters
**Range:**
- X (Easting): -20037508 to +20037508
- Y (Northing): -20048966 to +20048966

**Examples:**
```
London: X=-14207, Y=6711665
New York: X=-8238310, Y=4969803
Tokyo: X=15538711, Y=4256925
```

### Project CRS
**Use Case:** Match current project coordinate system
**Format:** Varies by project
**Benefit:** Ensures consistency with project data

## Tips and Tricks

### Coordinate Entry
- **Copy/Paste:** Coordinates can be copied from other applications
- **Precision:** Enter as many decimal places as needed
- **Validation:** Plugin validates coordinate format automatically
- **Negative Values:** Use minus sign for negative coordinates

### Efficient Workflow
1. **Set Default CRS:** Choose CRS that matches your primary data
2. **Use History:** Leverage coordinate history for repeated locations
3. **Layer Selection:** Use layer dropdown for automatic CRS setting
4. **Batch Operations:** Add multiple points, then toggle labels as needed

### Quality Control
- **Verify Location:** Always zoom to location before adding points
- **Check CRS:** Ensure selected CRS matches your coordinate format
- **Use Labels:** Enable labels to verify coordinate accuracy
- **Cross-Reference:** Compare with known landmarks or features

### Performance
- **Large Datasets:** Plugin handles hundreds of points efficiently
- **Memory Usage:** Minimal impact on QGIS performance
- **Rendering:** Points render quickly even at small scales

## Troubleshooting

### Common Issues

#### Coordinates Don't Appear in Expected Location
**Cause:** Wrong CRS selected
**Solution:** 
1. Check coordinate format (degrees vs. meters)
2. Verify CRS matches coordinate system
3. Try different CRS options

#### Points Not Visible
**Cause:** Points outside current map extent
**Solution:**
1. Use "Zoom to Location" first
2. Check coordinate values for typos
3. Verify CRS is correct

#### Labels Not Showing
**Cause:** Labels disabled or layer styling issues
**Solution:**
1. Click "Toggle Point Labels" to enable
2. Check layer is visible in Layers panel
3. Verify layer styling allows labels

#### Plugin Dialog Too Small
**Cause:** Display scaling or resolution issues
**Solution:**
1. Drag dialog corners to resize
2. Check QGIS interface scaling settings
3. Update to latest plugin version

### Error Messages

#### "Invalid Input"
- Check coordinate format (numbers only)
- Ensure both X and Y values are entered
- Verify decimal separator (use period, not comma)

#### "Transformation Error"
- CRS definitions may be missing
- Check QGIS CRS database
- Try alternative CRS

#### "No Points Layer Found"
- Create points first before toggling labels
- Check if "GoToXY Points" layer exists
- Verify layer hasn't been deleted

## Best Practices

### Data Management
- **Backup Points:** Export "GoToXY Points" layer regularly
- **Documentation:** Record coordinate sources and accuracy
- **Validation:** Cross-check important coordinates

### Workflow Integration
- **Project Setup:** Configure project CRS before using plugin
- **Layer Organization:** Keep GoToXY points in logical groups
- **Styling:** Apply consistent symbology to point layers

### Accuracy Considerations
- **Source Verification:** Verify coordinate accuracy from source
- **CRS Matching:** Ensure CRS matches coordinate format
- **Precision Limits:** Understand precision limits of coordinate systems

## Support and Resources

### Getting Help
- **Documentation:** Check this guide and README
- **Issues:** Report bugs on GitHub
- **Community:** Ask questions in QGIS forums

### Additional Resources
- [QGIS Documentation](https://docs.qgis.org/)
- [Coordinate Reference Systems](https://epsg.io/)
- [QGIS Tutorials](https://www.qgistutorials.com/)

### Plugin Updates
- Check for updates in QGIS Plugin Manager
- Review changelog for new features
- Backup projects before major updates

