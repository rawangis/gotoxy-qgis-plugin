# GoToXY QGIS Plugin

A user-friendly QGIS plugin for navigating to specific coordinates and adding point markers with advanced labeling capabilities.

![Plugin Icon](plugin/icon.png)

## Features

- 🎯 **Navigate to Coordinates**: Zoom to specific X,Y coordinates with precision
- 📍 **Add Point Markers**: Create point markers at specified locations
- 🗺️ **Multiple CRS Support**: 
  - WGS84 (EPSG:4326) - Geographic coordinates
  - Web Mercator (EPSG:3857) - Projected coordinates
  - Project CRS - Uses current project's coordinate system
- 🏷️ **Toggle Labels**: Show/hide coordinate labels on points with one click
- 📝 **Coordinate History**: Track and revisit your last 10 coordinate entries
- 🎨 **Professional Styling**: Custom point symbols with clear visibility
- 🔄 **Layer Integration**: Automatically use CRS from selected layers

## Installation

### From QGIS Plugin Repository (Recommended)
1. Open QGIS
2. Go to `Plugins` → `Manage and Install Plugins`
3. Search for "GoToXY"
4. Click `Install Plugin`

### Manual Installation
1. Download the latest release from the [Releases](releases/) page
2. In QGIS, go to `Plugins` → `Manage and Install Plugins`
3. Click `Install from ZIP`
4. Select the downloaded ZIP file
5. Enable the plugin in the plugin list

## Usage

### Basic Navigation
1. Click the GoToXY icon in the toolbar or access via `Plugins` → `Go To XY`
2. Enter your X and Y coordinates
3. Select the appropriate coordinate reference system (CRS)
4. Click **"Zoom to Location"** to navigate to the coordinates

### Adding Point Markers
1. Enter coordinates as above
2. Click **"Add Point"** to create a marker at the location
3. Points are added to a "GoToXY Points" layer

### Managing Labels
- Click **"Toggle Point Labels"** to show/hide coordinate labels
- Labels display the original coordinates in format `(X.xxxxxx, Y.xxxxxx)`
- Labels appear above points with white outline for visibility

### Using Coordinate History
- The plugin remembers your last 10 coordinate entries
- Double-click any item in the history list to quickly navigate back
- History persists during your QGIS session

### Layer Integration
- Select a layer from the dropdown to automatically use its CRS
- Useful when working with data in specific coordinate systems

## Coordinate Reference Systems

| CRS | Code | Use Case |
|-----|------|----------|
| WGS84 | EPSG:4326 | GPS coordinates, latitude/longitude |
| Web Mercator | EPSG:3857 | Web mapping, Google Maps style |
| Project CRS | Current | Match your project's coordinate system |

## Examples

### GPS Coordinates (WGS84)
- **X (Longitude)**: -118.2437 (Los Angeles)
- **Y (Latitude)**: 34.0522
- **CRS**: EPSG:4326

### Projected Coordinates (Web Mercator)
- **X (Easting)**: -13153204.0
- **Y (Northing)**: 4036313.0
- **CRS**: EPSG:3857

## Screenshots

![Main Dialog](screenshots/main-dialog.png)
*Main plugin dialog with all features*

![Points with Labels](screenshots/points-with-labels.png)
*Points displayed with coordinate labels*

## Requirements

- QGIS 3.0 or higher
- PyQt5 (included with QGIS)

## Development

### Building from Source
```bash
git clone https://github.com/rawan-na/gotoxy-qgis-plugin.git
cd gotoxy-qgis-plugin
# Copy plugin folder to QGIS plugins directory
```

### Plugin Structure
```
plugin/
├── GoToXY.py              # Main plugin logic
├── goto_xy_dialog.py      # Dialog class
├── GoToXY_dialog_base.ui  # UI definition
├── metadata.txt           # Plugin metadata
├── icon.png              # Plugin icon
├── resources.py          # Compiled resources
├── resources.qrc         # Resource definition
└── __init__.py           # Plugin initialization
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the GNU General Public License v2.0 - see the [LICENSE](LICENSE) file for details.

## Author

**Rawan**
- Email: rawan-na@hotmail.com
- GitHub: [@rawan-na](https://github.com/rawan-na)

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a detailed history of changes.

## Support

- 🐛 **Bug Reports**: [GitHub Issues](https://github.com/rawan-na/gotoxy-qgis-plugin/issues)
- 💡 **Feature Requests**: [GitHub Issues](https://github.com/rawan-na/gotoxy-qgis-plugin/issues)
- 📧 **Email**: rawan-na@hotmail.com

## Acknowledgments

- Built with [QGIS Plugin Builder](http://g-sherman.github.io/Qgis-Plugin-Builder/)
- Icons and design inspired by modern GIS applications
- Thanks to the QGIS community for feedback and testing

