# Awesome BIM Tools

I maintain this curated list of tools for BIM and the Autodesk ecosystem.
Each entry is checked before it is listed.
The same data powers [Best of BIM](https://sharafutdinov.online/bestofbim).

## Suggest a tool

[Open the suggestion form](https://github.com/sharafutdinovdi/awesome-bim-tools/issues/new?template=suggest-tool.yml) and include a public link to the tool.

## What gets listed

The list covers software a BIM practitioner or BIM developer uses: tools in the Autodesk ecosystem, other BIM authoring and coordination tools, and openBIM and IFC tools and viewers.
Generic CAD or 3D libraries, ERP or cost databases, abandoned projects, courses, services and job posts are out of scope.
Listings link to third-party software. Review a tool before you install it.

## For AI agents and scripts

Use [AGENTS.md](AGENTS.md) to find tools, suggest a new tool or correct a listing.
Read the [raw catalog JSON](https://raw.githubusercontent.com/sharafutdinovdi/awesome-bim-tools/main/dist/tools.json) in one request.
See the [catalog schema](schema/catalog.schema.json) and [tool schema](schema/tool.schema.json) for the data contract.

## Tools

<!-- BEGIN TOOLS -->

### Automation and scripting

| Name | Maker | Platforms | Pricing | What it does |
| --- | --- | --- | --- | --- |
| [Auto Finishes](<https://marketplace.autodesk.com/apps/e8f30727-4131-477b-bbd0-f1425b6e161c>) | Biminent | Revit | paid | Creates floor, wall and ceiling finishes in Revit from your own types, keeping openings cut and adding room data. |
| [Civil CAD Learning Solutions Productivity Tools](<https://marketplace.autodesk.com/apps/6f3e17ea-4a7c-4be6-a460-f6afb03119a7>) | Civil CAD Learning Solutions, LLC | Civil 3D | paid | Supports parking counts, part description renaming, dry utility modeling and labels at intersections in Civil 3D. |
| [BIM Project Suite](<https://ctcsoftware.com/product/bim-project-suite>) | CTC Software | Revit | freemium | Bundles Revit tools for sheet production, model data editing and project analysis. |
| [Dynamo](<https://github.com/DynamoDS/Dynamo>) | Autodesk and Dynamo contributors | Revit, Civil 3D, Standalone | open-source | Provides visual programming and textual scripting for computational design and automation. |
| [Generate Formwork](<https://marketplace.autodesk.com/apps/72791a65-3f17-49aa-8201-a85b24e4e316>) | Trisita Engineering LLP | Revit | paid | Automates concrete formwork creation and quantity calculation in Revit. |
| [GSA-Grasshopper](<https://github.com/arup-group/GSA-Grasshopper>) | Oasys (Arup) | Rhino | open-source | Provides a Grasshopper plugin for structural analysis using Oasys GSA. |
| [Id:door&#38;window](<https://marketplace.autodesk.com/apps/bc605cd2-ebfa-4257-800f-80e21d3e05b1>) | id:arq | Revit | paid | Creates configurable parametric doors and windows from more than ten preset types through a graphical interface. |
| [Ideate Automation](<https://ideatesoftware.com/ideate-automation>) | Ideate Software, GRAITEC Group | Revit | paid | Runs background Revit tasks such as exports, data extraction and warning reports. |
| [Bonus Tools](<https://bonustools.kiwicodes.com/public>) | KiwiCodes | Revit | paid | Bundles Revit commands for sheets, families, parameters, Excel exchange and quality control. |
| [Maestro](<https://www.maestroaec.com/>) | BLT SMRT, LLC | Revit, Dynamo | freemium | Creates and manages custom Revit ribbon interfaces and connects buttons to Python scripts, Dynamo graphs, and other resources. |
| [Naviate Accelerate](<https://www.naviate.com/naviate-for-revit/naviate-accelerate/>) | Symetri | Revit | paid | Provides Revit parameter editing, project cleanup, publishing and productivity commands. |
| [Open without Links (LinkLess)](<https://marketplace.autodesk.com/apps/6c7f009b-16ba-46da-bfad-f6dc99aa54f7>) | PROISAC-BIM-VDC | Revit | paid | Opens Revit files without loading links to other RVT files, CAD files, or DWF Markups. |
| [PARS-BIM : ARCHITECTURE TOOLS](<https://marketplace.autodesk.com/apps/c0da6c7e-c749-4270-8155-415fadb12c48>) | PARS-BIM | Revit | paid | Supports sheet management, rule-based modeling, and CAD-to-BIM conversion in Revit. |
| [pyRevit](<https://github.com/pyrevitlabs/pyRevit>) | pyRevit Labs | Revit | open-source | Provides a scripting environment, deployment utilities and productivity commands for Revit. |
| [Rockit](<https://rockcad.com.au/rockit/>) | Rock CAD Support | Revit | paid | Renames elements in bulk, searches project categories and materials, and publishes PDFs in Revit. |
| [Section Box Pro](<https://marketplace.autodesk.com/apps/38e18e6c-ce04-4f1b-964f-62cc9250eb09>) | Penguin Tools (PTP) | Revit | free | Creates precise 3D views around selected elements in Revit, with auto-naming, batch view creation, and buffer presets. |
| [SVS Exporter](<https://svsbimtools.com/exporter>) | SVS Team | Revit | free | Exports Revit sheets to PDF and DWG, exchanges schedules with Excel and exports IFC and Navisworks files. |
| [TabManager - Themes &#38; View Navigation](<https://marketplace.autodesk.com/apps/d2df7113-415c-4d65-97e4-85db80f698a9>) | NOVA Addins | Revit | paid | Provides custom UI themes, visual tab previews, and instant view search across open Revit models. |
| [Tool Palette Free](<https://marketplace.autodesk.com/apps/db3f1ce5-15d9-476b-98c8-64296f559109>) | BIMGrove | Revit | free | Creates responsive buttons from the active project's loaded families. |

### Documentation and sheets

| Name | Maker | Platforms | Pricing | What it does |
| --- | --- | --- | --- | --- |
| [Advanced Revision Cloud](<https://marketplace.autodesk.com/apps/a4dee151-99eb-4123-892e-25283ddd2776>) | PROISAC-BIM-VDC | Revit | paid | Manages Revision Clouds and creates Excel Reports for BIM projects. |
| [Archeform BIM for SketchUp](<https://archeform.eu/>) | Archeform s.r.o. | SketchUp | paid | Adds BIM elements, technical drawings, material schedules and IFC4 export to SketchUp. |
| [Tiny Tools](<https://www.archilizer.com/projects/tiny-tools>) | Archilizer | Revit | free | Duplicates Revit views and sheets and aligns viewports for drawing production. |
| [DetailManager](<https://marketplace.autodesk.com/apps/555591e8-8e6d-4e2f-83f0-c7983eda777d>) | CADManagerTools | AutoCAD, Civil 3D | free | Manages corporate level Autodesk AutoCAD Detail Drawings library. |
| [Export sheets to DWG](<https://mlabsolution.com/export-revit-sheets-to-dwg/>) | MLabs | Revit | paid | Exports multiple sheets to one DWG file with multiple layouts, model space or one layout. |
| [Glyph](<https://www.chaos.com/glyph>) | EvolveLAB / Chaos | Revit | paid | Automates Revit views, sheets, tags, dimensions and sheet packing. |
| [Ideate Sticky](<https://ideatesoftware.com/ideate-sticky>) | Ideate Software, GRAITEC Group | Revit | paid | Links formatted Excel, Word and PDF content into Revit project documentation. |
| [MorphLab](<https://marketplace.autodesk.com/apps/9a57d8b5-1abd-4263-80eb-7eadcf24a1e3>) | MorphBIM | Revit | free | Automates room documentation, tagging, dimensioning, sheet creation, and view placement. |
| [PRevisions](<https://marketplace.autodesk.com/apps/5b0b0573-fc26-480e-9ca5-9b6e7ba77a8c>) | Pholio Productivity Apps | AutoCAD, Civil 3D | free | Creates timestamped, commented backups of AutoCAD drawings and restores earlier revisions. |
| [ProSheets](<https://diroots.com/revit-plugins/revit-to-pdf-dwg-dgn-dwf-nwc-ifc-and-images-with-prosheets/>) | DiRoots | Revit | freemium | Batch exports Revit views and sheets to PDF, CAD, model and image formats. |
| [SheetGen](<https://diroots.com/revit-plugins/batch-create-revit-sheets-and-place-views-with-sheetgen/>) | DiRoots | Revit | free | Automates Revit sheet creation and management. |
| [TableGen](<https://diroots.com/revit-plugins/excel-to-revit-as-drafting-legend-and-schedule-views-with-tablegen/>) | DiRoots | Revit | paid | Imports spreadsheet tables into Revit legends, drafting views and schedules. |

### Data and parameters

| Name | Maker | Platforms | Pricing | What it does |
| --- | --- | --- | --- | --- |
| [bimroom](<https://www.bimroom.com/>) | Bimform AG | Revit | free | Provides access to generic and manufacturer BIM objects to search, place, and replace directly within Revit. |
| [Block references to/ from Excel® worksheet package](<https://marketplace.autodesk.com/apps/bf3a198b-fc48-4c1a-a170-e931b3459e1b>) | NTCL Soft | AutoCAD, Civil 3D | paid | Supports AutoCAD Block to Excel data exchange, batch Block attribute creation, and multi-file batch plotting. |
| [Export/ Import Excel](<https://mlabsolution.com/revit-export-import-excel/>) | MLabs | Revit | free | Exports Revit schedules to Excel and imports the edits back into the model. |
| [FamilyReviser](<https://diroots.com/revit-plugins/manage-revit-families-and-worksets-with-familyreviser/>) | DiRoots | Revit | freemium | Manages Revit families and worksets and exports families from projects. |
| [Ideate BIMLink](<https://ideatesoftware.com/ideate-bimlink>) | Ideate Software, GRAITEC Group | Revit | paid | Exports Revit model data to Excel and imports spreadsheet edits back into the model. |
| [IN-OUT-Coordinates (txt-csv-gsi-sdr)](<https://marketplace.autodesk.com/apps/c1cf9600-b07a-4413-b5d2-7000f76211b1>) | AHMED SABER | AutoCAD, Civil 3D | paid | Exports coordinates for polylines, points, blocks and circles in SDR, GSI, TXT and CSV formats and creates a table in AutoCAD. |
| [OneFilter](<https://diroots.com/revit-plugins/revit-advanced-filter-onefilter/>) | DiRoots | Revit | freemium | Finds and filters Revit elements, including searches in linked models. |
| [ParaManager](<https://diroots.com/revit-plugins/manage-revit-parameters-in-projects-and-families-with-paramanager/>) | DiRoots | Revit | free | Manages project, family and shared parameters in Revit. |
| [Shared Parameter Manager](<https://marketplace.autodesk.com/apps/a8fb4d2d-e1ef-45ba-854c-ec957b2464d7>) | Trisita Engineering LLP | Revit | free | Edits shared parameters in bulk, imports and exports Excel data, and validates parameters in Revit. |
| [SheetLink](<https://diroots.com/revit-plugins/revit-to-excel-sheetlink/>) | DiRoots | Revit | paid | Exports and edits Revit model data through spreadsheet workflows. |
| [Steelcase SmartTools for Autodesk® Revit®](<https://www.steelcase.com/steelcase-smarttools-for-revit/>) | Steelcase | Revit | free | Imports product families, planning ideas and material libraries from Steelcase and its community of brands into Revit. |

### Model QA and coordination

| Name | Maker | Platforms | Pricing | What it does |
| --- | --- | --- | --- | --- |
| [BIMcollab Zoom](<https://www.bimcollab.com/en/products/bimcollab-zoom/>) | BIMcollab | Standalone, IFC | freemium | Free IFC viewer with federation, Smart Views and BCF issues; paid licences add clash detection and IDS checks. |
| [bimrocket](<https://bimrocket.org/>) | Ajuntament de Sant Feliu de Llobregat | IFC, Web | open-source | Checks conditions on model objects and detects changes between two versions of an IFC file. |
| [Eazy Struct](<https://eazystruct.com/plugins/eazystruct/>) | Eazy Struct | Revit | free | Detects concrete mismatches between architectural and structural models, manages openings, and copies elements from links. |
| [Guardian](<https://www.getguardian.tech/>) | Guardian | Revit | paid | Enforces Revit standards, protects model elements and reports model and user activity. |
| [Ideate Explorer](<https://ideatesoftware.com/ideate-explorer>) | Ideate Software, GRAITEC Group | Revit | paid | Browses model elements, filters parameters and reviews Revit warnings. |
| [Pinly for Revit](<https://www.apps.atomatiq.io/pinly>) | atomatiq | Revit | freemium | Attaches comment threads and coordination feedback to Revit model elements. |
| [Revizto](<https://revizto.com/product/collaboration-hub>) | Revizto | Standalone | paid | Provides model review, clash automation and virtual reality with per-user or per-project licensing. |
| [Solibri](<https://www.solibri.com/>) | Solibri | Standalone | paid | Federates models and checks BIM information and geometry against validation rules. |

### MEP and electrical

| Name | Maker | Platforms | Pricing | What it does |
| --- | --- | --- | --- | --- |
| [AB MEP Supports](<https://marketplace.autodesk.com/apps/915bf475-4eca-4324-aaad-2c30ecbd6cea>) | AB Adv Tools | Revit | paid | Creates pipe, duct and cable tray supports hosted to linked structure and kept in step with their runs. |
| [AG Hanger Generator](<https://marketplace.autodesk.com/apps/f8a0348c-f102-424c-ad1c-3bd069f97935>) | BIM Minutes | Revit | paid | Creates hangers automatically on pipes, ducts, conduits and cable trays in Revit. |
| [Atomatiq Electrical Pack](<https://www.apps.atomatiq.io/electrical-pack>) | atomatiq | Revit | paid | Calculates voltage drop, sizes wires and generates synchronized single-line diagrams in Revit. |
| [Cable Modeling](<https://marketplace.autodesk.com/apps/4b4cb6a7-10ef-4c75-a6df-b2ff4fb7cdbf>) | ABM&#95;Engineer | Revit | paid | Creates cables as conduits over existing cable trays in host or linked models and facilitates cable BOQ. |
| [Cables Generator](<https://marketplace.autodesk.com/apps/bd530034-f296-408e-84fc-5eab526493fc>) | BIM Minutes | Revit | paid | Creates cables lying over trays or between Electrical Manholes. |
| [Easy Openings](<https://marketplace.autodesk.com/apps/c9433041-9a26-4a2b-89ff-7653cb133eb8>) | PROISAC-BIM-VDC | Revit | paid | Creates openings in walls, slabs, beams, columns and ceilings for ducts, pipes, trays, conduits or families. |
| [PARS-BIM : MEP TOOLS](<https://marketplace.autodesk.com/apps/624f9391-0ee2-451a-9bc1-742c58aa9768>) | PARS-BIM | Revit | paid | Adds Revit tools for pipe and duct routing, clash review, sheet management and other MEP tasks. |

### AI and MCP

| Name | Maker | Platforms | Pricing | What it does |
| --- | --- | --- | --- | --- |
| [AEC Pilot](<https://www.aecpilot.com/>) | 7Dimensions | Revit, Navisworks, AutoCAD, Civil 3D | paid | Runs an AI chat and a local MCP server inside Revit, AutoCAD, Civil 3D and Navisworks to query and edit the open model. |
| [BIMwright rvt-mcp](<https://github.com/bimwright/rvt-mcp>) | BIMwright contributors | Revit | open-source | Provides local Revit MCP tools, C&#35; execution and optional reusable personal tools through ToolBaker. |
| [Finch](<https://www.finch3d.com/product>) | Finch / Chaos | Revit, Forma, Rhino, Archicad, Web | freemium | Generates floor plans and connects Forma massing to Revit BIM workflows. |
| [Horizun Revit MCP](<https://github.com/HorizunGroup/horizun-revit-mcp>) | Horizun Group | Revit | open-source | Connects MCP clients to Revit for typed modelling, drawings, audits, quantities and exports. |
| [KenLP Revit MCP Server](<https://github.com/KenLP/RevitMCPServer>) | KenLP | Revit | open-source | Exposes named Revit query and editing tools with dry runs and atomic batch transactions. |
| [MCP Server for Revit (Python)](<https://github.com/mcp-servers-for-revit/mcp-server-for-revit-python>) | mcp-servers-for-revit | Revit | open-source | Provides an MCP server and pyRevit Routes bridge to give LLMs access to Revit models and Python execution. |
| [MCP Servers for Revit](<https://github.com/mcp-servers-for-revit/mcp-servers-for-revit>) | mcp-servers-for-revit / Sparx contributors | Revit | open-source | Connects MCP clients to Revit through a TypeScript server, Revit plugin and command set. |
| [Qonic AI](<https://help.qonic.com/documentation/qonic-application/data-and-collaboration/qonic-ai>) | Qonic | Web | paid | Finds, checks and edits BIM data and geometry through agents inside Qonic's IFC-based environment. |
| [Revit Model MCP](<https://sharafutdinov.online/products/revit-model-mcp>) | Dinar Sharafutdinov | Revit | open-source | Connects MCP clients to live Revit models for querying, auditing and model operations. |
| [Snaptrude Agent](<https://www.snaptrude.com/>) | Snaptrude | Web | paid | Turns briefs and prompts into editable Snaptrude design models, with paid BIM and export workflows. |
| [TestFit Site Solver](<https://www.testfit.io/product/site-solver>) | TestFit | Standalone, Revit | paid | Generates site feasibility layouts and transfers site and building geometry through a Revit add-in. |
| [Veras](<https://www.chaos.com/veras>) | Chaos | Revit, Forma, SketchUp, Rhino, Archicad | paid | Generates AI visualizations from design geometry, sketches and reference images. |

### Visualization

| Name | Maker | Platforms | Pricing | What it does |
| --- | --- | --- | --- | --- |
| [Astral3D](<https://github.com/mlt131220/Astral3D>) | mlt131220 | Web, IFC | open-source | Web 3D editor that displays RVT, IFC, glTF and other model formats. |
| [Enscape](<https://www.chaos.com/enscape>) | Chaos | Revit, Rhino, SketchUp, Archicad | paid | Real-time rendering and VR walkthroughs inside Revit, SketchUp, Rhino, Archicad and Vectorworks. |
| [Model Motion](<https://sharafutdinov.online/products/model-motion>) | Dinar Sharafutdinov | Revit, Navisworks, IFC, Web | free | Turns a Revit, IFC or Navisworks NWC model into a turntable, build sequence or floor by floor MP4 video in the browser. |
| [NavVis IVION Add-In for Autodesk® Revit®](<https://www.navvis.com/integrations/autodesk/revit>) | NavVis GmbH | Revit | free | Compares a Revit model side by side with NavVis IVION 360-degree images and point clouds; needs an IVION site. |
| [Neurorenders](<https://neurorenders.com/revit-ai-rendering>) | Neurorenders | Revit | paid | Provides AI render enhancement for user-selected Revit 3D view images through the Neurorenders cloud service. |
| [Leia - glTF Exporter](<https://e-verse.com/leia-plugin/>) | e-verse | Revit | open-source | Exports glTF files from Revit 3D views with selected properties. |

### Interoperability and IFC

| Name | Maker | Platforms | Pricing | What it does |
| --- | --- | --- | --- | --- |
| [BIMCraft](<https://github.com/IPedrax/BIMCraft>) | IPedrax and contributors | Standalone, IFC | open-source | Open-source BIM authoring app in Rust that follows the Revit workflow and reads RVT and RFA files. |
| [Bonsai](<https://bonsaibim.org/>) | IfcOpenShell contributors | Blender, IFC | open-source | Authors and edits native IFC models within Blender. |
| [compas&#95;ifc](<https://compas.dev/compas_ifc/>) | compas-dev | IFC | open-source | Opens IFC files and exposes spatial hierarchy, relationships, and geometric representations through a Python API. |
| [engine&#95;web-ifc](<https://github.com/ThatOpen/engine_web-ifc>) | ThatOpen | IFC, Web | open-source | Reads and writes IFC files with JavaScript and fetches model geometry or properties. |
| [Information Delivery Specification (IDS)](<https://github.com/buildingSMART/IDS>) | buildingSMART | IFC | free | buildingSMART standard for writing computer-checkable information requirements for IFC models, in XML. |
| [IES Sync for Revit](<https://www.iesve.com/products/ies-sync>) | Integrated Environmental Solutions | Revit, Standalone | paid | Prepares and transfers Revit analytical geometry for building-performance analysis in IES VE. |
| [IfcConvert](<https://docs.ifcopenshell.org/ifcconvert.html>) | IfcOpenShell contributors | Standalone, IFC | open-source | Converts IFC models into other geometry and data formats from the command line. |
| [revit-ifc](<https://github.com/Autodesk/revit-ifc>) | Autodesk | Revit, Navisworks, IFC | open-source | Provides Link IFC, IFC export, and the IFC export UI for Revit and improves Navisworks import. |
| [Rhino.Inside.Revit](<https://www.rhino3d.com/inside/revit/>) | Robert McNeel &#38; Associates | Revit, Rhino | open-source | Embeds Rhino and Grasshopper within Revit for geometry and BIM workflows. |
| [Speckle for Blender](<https://speckle.systems/integrations/blender>) | Speckle | Blender | open-source | Publishes Blender objects to Speckle and loads models from CAD and BIM tools. |
| [Speckle for Revit](<https://speckle.systems/integrations/revit>) | Speckle | Revit | open-source | Exchanges Revit geometry and object data with other design tools through Speckle connectors. |
| [Speckle for SketchUp](<https://speckle.systems/integrations/sketchup>) | Speckle | SketchUp | open-source | Publishes SketchUp models to Speckle and loads models from other design tools. |
| [xeokit-convert](<https://github.com/xeokit/xeokit-convert>) | xeokit | Standalone, IFC | open-source | Converts BIM and AEC models into XKT files for loading into browser viewers. |

### Developer tools

| Name | Maker | Platforms | Pricing | What it does |
| --- | --- | --- | --- | --- |
| [CadAddinManager](<https://chuongmep.com/posts/2022-04-28-CAD-Civil3D-Addin-Manager.html>) | chuongmep | AutoCAD, Civil 3D | open-source | Reloads and runs AutoCAD or Civil 3D add-ins during development without restarting the application. |
| [iTwin.js](<https://www.itwinjs.org/>) | Bentley Systems | Web | open-source | TypeScript libraries from Bentley for building infrastructure digital twin applications. |
| [Nice3point Revit Templates](<https://github.com/Nice3point/RevitTemplates>) | Nice3point | Revit | open-source | Scaffolds .NET Revit add-in projects with multi-version project templates. |
| [RevitDevTool](<https://trgiangv.github.io/RevitDevTool/>) | trgiangv | Revit, AutoCAD, Civil 3D | open-source | Runs scripts and add-ins in live Revit or AutoCAD sessions, with debugging, testing and geometry preview. |
| [RevitDBExplorer](<https://github.com/NeVeSpl/RevitDBExplorer>) | NeVeSpl | Revit | open-source | Provides Revit database exploration to edit parameter values, query the database and visualize geometrical features of elements. |
| [RevitLookup](<https://github.com/lookup-foundation/RevitLookup>) | Lookup Foundation | Revit | open-source | Inspects Revit database elements, properties, parameters and object relationships. |
| [RevitUnit](<https://github.com/Nice3point/RevitUnit>) | Nice3point | Revit | open-source | Runs unit tests and hooks for Revit add-ins within Revit's single-threaded API context. |
| [speckle-server](<https://speckle.systems/>) | specklesystems | Web | open-source | Provides a Server, Frontend, 3D Viewer and JS utilities to stream objects from the Speckle Server API. |
| [specklepy](<https://docs.speckle.systems/developers/sdks/python/introduction>) | Speckle | Standalone | open-source | Provides a Python SDK to send and receive data from a Speckle Server and interact with the Speckle API. |
| [XbimGeometry](<https://github.com/xBimTeam/XbimGeometry>) | xBimTeam | IFC | open-source | Provides geometric and topological operations to visualise models in 3D as a tessellated scene or mesh. |

<!-- END TOOLS -->

## Names and logos

Product names and logos belong to their owners.
A listing does not imply endorsement or partnership.
If you make a listed tool and want an entry changed or removed, [open an issue](https://github.com/sharafutdinovdi/awesome-bim-tools/issues/new?template=change-or-remove.yml).
