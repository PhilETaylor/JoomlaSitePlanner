# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Joomla Site Planner is a Joomla extension package that helps track content completion for websites. It creates a visual sitemap showing which pages need content (words, photos, documents, etc.) using color-coded indicators:
- Red icons: content needed
- Green icons: content complete
- Grey icons: content incomplete

The system works by adding radio button fields to Joomla article and K2 item editors, then rendering a hierarchical tree-based sitemap in the frontend.

## Build and Development Commands

**Build the package:**
```bash
./build.sh
```
This script creates individual ZIP installers for each extension in the `packages/` directory and a combined package `pkg_siteplanner.zip` in the root.

**Structure of build output:**
- `packages/com_siteplan.zip` - Main component
- `packages/plg_content_siteplan.zip` - Joomla content plugin
- `packages/plg_k2_siteplan.zip` - K2 plugin
- `packages/joomla_sitemap_planner.zip` - Frontend template
- `pkg_siteplanner.zip` - Combined package installer

**No automated tests or linting configured** - testing requires manual installation in a Joomla environment.

## Architecture

### Package Components

**1. Main Component (com_siteplan/)**
The core component following Joomla's MVC pattern with admin and site sections:

- **Admin section** (`com_siteplan/admin/`):
  - Configuration interface (`config.xml`) - defines up to 6 customizable content types with icons and tooltips
  - Access control (`access.xml`)
  - Custom form field (`elements/visualimagelist.php`) for icon selection

- **Site section** (`com_siteplan/site/`):
  - Main map builder (`helpers/buildmap.php`) - contains `SiteplanBuildmap` class
  - Views render the visual sitemap with HTML/CSS
  - JavaScript uses Modernizr for SVG fallback to PNG

**2. Content Plugin (plg_content_siteplan/)**
Extends Joomla article and category editors by dynamically injecting radio button fields for each enabled content type. The `onContentPrepareForm()` method builds XML form definitions at runtime based on component configuration.

**3. K2 Plugin (plg_k2_siteplan/)**
Similar to content plugin but for K2 items and categories. Dynamically rewrites its own XML definition file on construction to match the component's configuration (see lines 42-162 in `plg_k2_siteplan/siteplan.php`).

**4. Frontend Template (joomla_sitemap_planner/)**
Minimal template providing fullscreen display of the sitemap. Uses SCSS source files in `scss/` directory.

### Core Map Building Logic

The `SiteplanBuildmap` class in `com_siteplan/site/helpers/buildmap.php` is the heart of the system:

1. **createMap()** - Queries Joomla's menu system and recursively builds a data structure representing the site hierarchy
2. **getChildren()** - Recursively fetches child menu items and determines their component type:
   - Joomla articles (`view=article`)
   - Joomla categories (`view=category`) - automatically includes all articles in category
   - K2 item lists (`com_k2&view=itemlist`)
   - K2 individual items (`com_k2&view=item`)
3. **getAttribs()** - Retrieves stored content completion status from database (stored in article `attribs`, category `params`, or K2 `plugins` JSON fields)
4. **make_node()** - Generates HTML for each sitemap node with status icons and context menu
5. **buildMap()** - Renders the tree structure with proper CSS classes for connective lines

### Configuration System

The component supports 6 configurable content types (admin/config.xml). Each type has:
- Enable/disable toggle
- Custom label (e.g., "Words", "Images", "Video")
- Icon selection from `components/com_siteplan/images/types/`
- Three status states: NEEDED, INCOMPLETE, DONE
- Custom tooltip text for each status

Configuration is read via `JComponentHelper::getParams('com_siteplan')` and used to:
- Generate plugin form fields dynamically
- Render status icons in the sitemap
- Determine which content types to display

### Email Integration

The sitemap nodes include mailto links (configurable in component options) allowing content managers to email requests directly from the map. Subject line includes site name and menu title (see buildmap.php:338).

## Important Technical Notes

**Database queries:** The codebase uses direct SQL queries (not Joomla's query builder) extensively in buildmap.php. Menu items link to content via the `link` field which must be parsed to extract IDs.

**Permissions:** Edit access is checked per-node using Joomla's ACL: `$user->authorise($action, $asset)`. Only users with edit permissions see "Edit" links in node context menus.

**Recursive rendering:** The `buildMap()` function (lines 517-555) recursively renders nodes and manages CSS classes for visual connectors based on position (first/last/sole child) and whether there are grandchildren.

**Plugin XML rewriting:** The K2 plugin unconventionally rewrites its own XML manifest file on every admin page load to stay in sync with component configuration. This requires write permissions to `/plugins/k2/siteplan/siteplan.xml`.

**Frontend JavaScript:** Site uses jQuery and Modernizr. Context menus and expandable tree sections are handled via `siteplan.js`.

## File Locations

**Key files when making changes:**
- Configuration options: `com_siteplan/admin/config.xml`
- Map rendering logic: `com_siteplan/site/helpers/buildmap.php`
- Content plugin: `plg_content_siteplan/siteplan.php`
- K2 plugin: `plg_k2_siteplan/siteplan.php`
- Frontend styles: `com_siteplan/site/css/siteplan.css` (compiled from `scss/`)
- Package manifest: `pkg_siteplanner.xml`

**Language files:** Located in `language/` subdirectories within each extension. Translation keys follow Joomla convention (e.g., `COM_SITEPLAN_*`, `PLG_CONTENT_SITEPLAN_*`).

## Development Workflow

1. Make code changes to the appropriate extension directory
2. Run `./build.sh` to create installation packages
3. Install/upgrade in a Joomla test environment using the generated ZIP files
4. Test changes manually through Joomla admin and frontend
5. Commit changes and push to the `claude/init-project-01PmNvGE6iQfCA5VsKhRANis` branch

**Version numbers** are set in XML manifests:
- `pkg_siteplanner.xml` (line 8) - package version
- `com_siteplan/siteplan.xml` (line 10) - component version
- Plugin XML files - individual plugin versions
