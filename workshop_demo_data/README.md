## Files in this folder

| File | Purpose |
|---|---|
| `FAIReWorkshop_demodata.xlsx` | Practice data for filling in the FAIRe sampleMetadata sheet |
| `gbr2022_with_errors.xlsx` | FAIRe data with formatting errors added on purpose, to demonstrate FAIRe-fier (the FAIRe template verifier) |

## Downloading the files

**Option 1: In R**

1. Set your working directory to where you want the files, e.g. `setwd("~/Documents")`.
2. Run the code below. It creates a folder called `FAIRe_workshop_demo_data` and downloads both files into it.

```r
dir.create("FAIRe_workshop_demo_data", showWarnings = FALSE)

base_url <- "https://raw.githubusercontent.com/FAIR-eDNA/Workshop/main/workshop_demo_data/"

# mode = "wb" keeps Excel files from being corrupted on Windows
download.file(paste0(base_url, "FAIReWorkshop_demodata.xlsx"),
              destfile = "FAIRe_workshop_demo_data/FAIReWorkshop_demodata.xlsx",
              mode = "wb")

download.file(paste0(base_url, "gbr2022_with_errors.xlsx"),
              destfile = "FAIRe_workshop_demo_data/gbr2022_with_errors.xlsx",
              mode = "wb")
```

**Option 2: In your browser**

Click a file name above, then click the download button (↓) at the top right of the file view.
