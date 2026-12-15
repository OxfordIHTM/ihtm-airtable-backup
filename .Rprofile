## Load .env if present
if (file.exists(".env")) {
  try(readRenviron(".env"), silent = TRUE)
}


## Set repos options ----
options(
  repos = c(
    IHTM = "https://oxfordihtm.r-universe.dev",
    ropenscilabs = "https://ropenscilabs.r-universe.dev",
    CRAN = "https://cloud.r-project.org"
  )
)

source("renv/activate.R")

