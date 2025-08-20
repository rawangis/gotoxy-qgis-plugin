# Installation Guide

This guide provides detailed instructions for installing the GoToXY QGIS Plugin.

## Prerequisites

- **QGIS Version**: 3.0 or higher
- **Operating System**: Windows, macOS, or Linux
- **Python**: PyQt5 (included with QGIS installation)

## Installation Methods

### Method 1: QGIS Plugin Repository (Recommended)

1. **Open QGIS**
   - Launch QGIS on your computer

2. **Access Plugin Manager**
   - Go to `Plugins` → `Manage and Install Plugins...`
   - Or use keyboard shortcut `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS)

3. **Search for Plugin**
   - In the search box, type "GoToXY"
   - The plugin should appear in the search results

4. **Install Plugin**
   - Click on "GoToXY" in the results
   - Click the `Install Plugin` button
   - Wait for installation to complete

5. **Verify Installation**
   - The plugin should now appear in the `Installed` tab
   - Check that it's enabled (checkbox should be checked)

### Method 2: Install from ZIP File

1. **Download Plugin**
   - Download the latest `gotoxy-plugin.zip` from the [Releases](../releases/) page
   - Save it to a location you can remember

2. **Open Plugin Manager**
   - In QGIS, go to `Plugins` → `Manage and Install Plugins...`

3. **Install from ZIP**
   - Click on the `Install from ZIP` tab
   - Click the `...` button to browse for the ZIP file
   - Select the downloaded `gotoxy-plugin.zip` file
   - Click `Install Plugin`

4. **Enable Plugin**
   - Go to the `Installed` tab
   - Find "GoToXY" in the list
   - Check the checkbox to enable it

### Method 3: Manual Installation (Advanced)

1. **Locate QGIS Plugins Directory**
   
   **Windows:**
   ```
   C:\Users\[username]\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins\
   ```
   
   **macOS:**
   ```
   ~/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins/
   ```
   
   **Linux:**
   ```
   ~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/
   ```

2. **Extract Plugin**
   - Extract the plugin ZIP file
   - Copy the `gotoxy` folder to the plugins directory

3. **Restart QGIS**
   - Close and reopen QGIS
   - The plugin should appear in the Plugin Manager

## Verification

### Check Plugin is Loaded
1. Go to `Plugins` → `Manage and Install Plugins...`
2. Click on the `Installed` tab
3. Look for "GoToXY" in the list
4. Ensure the checkbox is checked (enabled)

### Check Toolbar Icon
- Look for the GoToXY icon in the QGIS toolbar
- The icon should show a crosshair with coordinate grid

### Test Plugin
1. Click the GoToXY icon or go to `Plugins` → `Go To XY`
2. The plugin dialog should open
3. Try entering test coordinates (e.g., 0, 0) and clicking "Zoom to Location"

## Troubleshooting

### Plugin Shows as "Broken"
**Symptoms:** Plugin appears with warning icon and "broken" status

**Solutions:**
1. **Update QGIS:** Ensure you're using QGIS 3.0 or higher
2. **Reinstall Plugin:** Remove and reinstall the plugin
3. **Check Dependencies:** Ensure PyQt5 is available (usually included with QGIS)

### Plugin Not Appearing
**Symptoms:** Plugin doesn't show in the plugin list

**Solutions:**
1. **Check Installation Path:** Verify files are in correct plugins directory
2. **Restart QGIS:** Close and reopen QGIS completely
3. **Check Permissions:** Ensure you have write permissions to plugins directory

### Toolbar Icon Missing
**Symptoms:** Plugin is enabled but no toolbar icon appears

**Solutions:**
1. **Reset Toolbars:** Go to `View` → `Toolbars` and reset
2. **Check Plugin Menu:** Look under `Plugins` → `Go To XY`
3. **Reinstall Plugin:** Remove and reinstall to reset interface

### Dialog Won't Open
**Symptoms:** Clicking icon or menu item doesn't open dialog

**Solutions:**
1. **Check QGIS Log:** Go to `View` → `Panels` → `Log Messages`
2. **Restart QGIS:** Close and reopen QGIS
3. **Check Python Console:** Open Python console for error messages

## Uninstallation

### Remove via Plugin Manager
1. Go to `Plugins` → `Manage and Install Plugins...`
2. Click on the `Installed` tab
3. Find "GoToXY" and click on it
4. Click `Uninstall Plugin`

### Manual Removal
1. Navigate to the QGIS plugins directory (see paths above)
2. Delete the `gotoxy` folder
3. Restart QGIS

## System Requirements

### Minimum Requirements
- **QGIS:** 3.0
- **RAM:** 512 MB (as required by QGIS)
- **Disk Space:** 2 MB for plugin files

### Recommended Requirements
- **QGIS:** 3.16 or higher
- **RAM:** 2 GB or more
- **Disk Space:** 10 MB for plugin and data

## Support

If you encounter issues during installation:

1. **Check Documentation:** Review this guide and the main README
2. **Search Issues:** Look at [GitHub Issues](https://github.com/rawan-na/gotoxy-qgis-plugin/issues)
3. **Report Bug:** Create a new issue with:
   - QGIS version
   - Operating system
   - Installation method used
   - Error messages (if any)
   - Steps to reproduce

## Version Compatibility

| QGIS Version | Plugin Version | Status |
|--------------|----------------|--------|
| 3.0 - 3.15   | 1.1.0         | ✅ Supported |
| 3.16+        | 1.1.0         | ✅ Recommended |
| 2.x          | Not supported | ❌ Incompatible |

## Next Steps

After successful installation:
1. Read the [User Guide](USER_GUIDE.md)
2. Try the [Examples](EXAMPLES.md)
3. Explore [Advanced Features](ADVANCED.md)

