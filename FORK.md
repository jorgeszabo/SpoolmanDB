# SpoolmanDB fork

This fork maintains a public filament catalog derived from [Donkie/SpoolmanDB](https://github.com/Donkie/SpoolmanDB). The source lives on `main`. The [catalog branch](https://github.com/jorgeszabo/SpoolmanDB/tree/catalog) contains the published JSON files used by Spoolman. Only the compiled catalog and material definitions are needed by the server.

## Polymaker PETG

The [US store](https://shop.polymaker.com/products/petg?variant=45079221108793) lists 24 new-formula 1 kg colors, SKUs PB05001 through PB05024, at 1.75 mm. Color names and hex codes come from the store. The four Galaxy colors have the sparkle pattern described in the [product guide](https://wiki.polymaker.com/polymaker-products/polymaker-filaments/prime-materials/petg/polymaker-tm-petg-new). Temperatures and density follow the [technical data sheet](https://cdn.shopify.com/s/files/1/0548/7299/7945/files/PETG_TDS_Polymaker_297e875c-5d38-4d2b-ba68-eef8916de183.pdf?v=1772830046).

**Print settings** — The product guide gives 240–260 °C for the nozzle and 60–70 °C for the bed. This catalog retains both ranges and uses their midpoints (250 °C and 65 °C) as editable starting values for clients that only read single temperatures. These are catalog defaults. Polymaker provides no printer-specific Prusa preset on the [linked profiles page](https://wiki.polymaker.com/polymaker-products/printer-profiles/legacy-profiles-by-material/pet-petg/polymaker-tm-petg-new).

**Provisional empty spool weight** — The 140 g cardboard tare comes from the label on a Teal spool (PB05009). This fork uses that nominal weight for the 1 kg range pending a scale measurement. Verify the bare spool weight before submitting these entries upstream.

The 3 kg Clear listing uses the same SKU and EAN as the older PolyLite Clear. The 5 kg listings are marked old formula. Existing PolyLite entries are unchanged.

## Updating the catalog

Review upstream changes before merging. Check for overlapping entries and preserve stable filament IDs. Follow the validation steps in [CONTRIBUTING.md](CONTRIBUTING.md). Publish the generated `filaments.json` alongside `materials.json` on the separate catalog branch after validation. Changes on main alone do not update the feed.
