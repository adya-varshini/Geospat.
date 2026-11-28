ZEALANDIA PROJECT  |  online address: https://adya-varshini.github.io/DAppt.adya/

WHAT IS IN HERE
  zealandia_slides.qmd    slides (space globe), last slide = QR to the exercise
  zealandia_handout.qmd   APA handout (A4) with affidavit + checklist (all checked)
  overview.qmd            page for QR 1 (what you teach + R basics)
  exercise.qmd            page for QR 2 (beginner exercise, R runs in the browser)
  zealandia_gebco.R       run once in RStudio: makes zealandia_map.png + zealandia_hist.png
  qr/                     QR1_start_overview.png (show at the start), QR2_exercise.png
  _quarto.yml             site_url is already set to your address
  data/                   put the GEBCO .tif files here (they are NOT uploaded to GitHub)

STEP 1  Put your two GEBCO files (GeoTIFF or .nc) into data/
        (A: N -10, S -60, W 155, E 180 | B: N -10, S -60, W -180, E -165). One file also works.
STEP 2  RStudio: open the project folder, open zealandia_gebco.R, click Source.
        Check that zealandia_map.png and zealandia_hist.png now exist in the project folder.
STEP 3  Terminal:  quarto render      (needs Quarto 1.9 or newer; first time: quarto install tinytex)
        Result: docs/ with slides, overview, exercise, handout HTML + handout PDF.
STEP 4  Upload to GitHub (repository DAppt.adya): Git tab > tick all files > Commit > Push.
        Settings > Pages > Branch main, folder /docs. Wait 2 minutes, then open:
        https://adya-varshini.github.io/DAppt.adya/overview.html
STEP 5  Slides PDF: open docs/zealandia_slides.html in Chrome, add ?print-pdf to the address, wait ~10 s,
        Ctrl+P > Save as PDF > Margins: None > Background graphics ON.
STEP 6  ILIAS: .qmd + .html + .pdf of slides AND handout. Pull request: hubchev/make_a_pull_request.

PRESENT: open docs/zealandia_slides.html in CHROME, press F. Wait 2 s on slide 1 (the globe zooms in).
