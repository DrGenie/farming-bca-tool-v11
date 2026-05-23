SOIL CRC Benefit-Cost Analysis Tool
===================================

A web-based benefit-cost analysis decision aid for agricultural production
trials. Open index.html in a browser or deploy the whole folder to a static
host such as GitHub Pages — no build step or server is required.

Files
-----
- index.html ............ Main application (7 tabs: Introduction, Data,
                          Settings, Results, Sensitivity, Report, Help)
- styles.css ............ Stylesheet (single source of truth)
- app.js ................ Application logic, charts and report generation
- guide.html ............ Full user guide
- soil_crc_bca_template.xlsx ... Standard data-entry template
- example_data.xlsx ...... Sample workbook (also loadable via "Load sample data")
- wheat_trial_abare_based_12tx4reps-FA-140426.xlsx ... Example trial dataset
- logo_uon_white.png / logo_soil_white.png ... White logos (dark header/footer)
- logo_university_newcastle.jpg / logo_soil_crc.png ... Badge logos (report)
- logo1.png / logo2.png .. Legacy logo copies (retained for compatibility)

Design
------
The interface follows the visual language of the Australian Government
Agriculture Design System (AgDS / Department of Agriculture, Fisheries and
Forestry): a deep-green dark header and footer, a white content body, charcoal
and neutral-grey text, a disciplined system-colour status set, system-font
typography, restrained radii and borders, accessible focus states, and a fully
responsive layout across desktop, tablet and mobile.

Notes
-----
- Direct costs are calculated internally from the workbook component fields.
- Word reports export as Word-compatible MHTML with publication-style tables,
  chart images, and a generated date/time stamp and report ID.
