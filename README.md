# art-validator

Says no to artwork that will not survive direct-to-garment printing, before it
reaches a press and becomes 500 ruined shirts.

Python · owned by **production**

## What it rejects

| Check | Threshold | Why |
|---|---|---|
| Effective DPI | < 150 at print size | Visible dithering on cotton |
| Colour profile | Not sRGB or CMYK | The RIP guesses, and guesses badly |
| Transparency | Alpha on non-DTG garments | Screen printing has no alpha channel |
| Bleed | < 3 mm on wraparounds | Trims into the design |
| File size | > 40 MB | Times out the RIP |

The 150 DPI floor is measured at the requested print size, not the file's
nominal DPI. A 300 DPI file scaled to a 14-inch chest print is not a 300 DPI
print, and the number of people who need to be told this remains constant.

## Running locally

```bash
uv run uvicorn art_validator.app:app --reload   # :8100
uv run pytest
```
