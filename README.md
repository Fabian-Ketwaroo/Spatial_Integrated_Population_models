# An Integrated Population Model to Incorporate Spatio-Temporal Heterogeneity in Demographic Rates

Fabian R. Ketwaroo, Matia H. Muller, James F. Saracco and Michael Schaub

## Abstract
 

  1. Demographic processes in populations are inherently heterogeneous across both space and time. Many ecological models explicitly account for temporal heterogeneity in the demographic rates that govern these processes, but assume spatial homogeneity. Ignoring spatial heterogeneity can bias inference, limit predictive performance, and obscure key spatial structure in demographic rates. Integrated population models (IPMs) offer a powerful framework to estimate spatio-temporal demographic rates by combining diverse ecological data sources collected from multiple sampling locations. However, to accomplish this, IPMs face significant statistical and computational hurdles, including misalignment between different data sources and the need to efficiently account for residual spatial autocorrelation.

 2. We present a novel Bayesian spatially explicit integrated population model (sIPM) which integrates population count and capture–recapture data from multiple sampling locations to estimate and predict continuous spatio-temporal demographic rates, such as survival, recruitment and population growth rate, across large spatial domains. This framework employs a joint likelihood approach with change of support to flexibly accommodate spatial and spatio-temporal data misalignment, and incorporates a nearest-neighbor Gaussian process to efficiently model residual spatial autocorrelation and generate spatial predictions. 

 3. We assess the performance of our sIPM through an extensive simulation study. Results show that our approach provides unbiased and precise estimates and predictions of spatio-temporal demographic rates, even in the presence of significant data misalignment and residual spatial autocorrelation. We demonstrate the utility of our method by analyzing data on Gray Catbirds (*Dumetella carolinensis*) from the North American Breeding Bird Survey and the Monitoring Avian Productivity and Survivorship program across the eastern coast of North America from 2004-2014. This analysis results in continuous maps of apparent survival, recruitment and population growth rate, thereby revealing important spatio-temporal variations in demographic rates that would have been obscured by traditional, spatially homogeneous IPMs.


 4. Our sIPM offers a robust and computationally efficient method for studying spatio-temporal variation in demographic processes across large areas, even in the presence of data misalignment and residual spatial autocorrelation. Ultimately, this framework, currently best suited to well-monitored taxa with geo-referenced, spatially replicated demographic and count data, offers a path toward the spatially targeted strategies necessary for effective conservation and management.


    

 
## Publication
 
Published in *Methods in Ecology and Evolution* (2026): <https://doi.org/10.1111/2041-210x.70454>
 
 
## Repository contents

This repository contains the code and data of the article: the spatially explicit integrated population model (sIPM), its application to Gray Catbird data and the simulation study. The code and data are archived on Zenodo: <https://doi.org/10.5281/zenodo.22029221>.

| Item | Description |
|---|---|
| [`packages_needed.R`](packages_needed.R) | Installs and loads all R packages used in the simulation study and case study. |
| [`Case Study/`](Case%20Study) | Scripts to reproduce the sIPM analysis of Gray Catbird data: model fitting, posterior summaries, spatial predictions and figures. Includes the cleaned data. See [`Case Study/README.md`](Case%20Study/README.md). |
| [`Simulation study/`](Simulation%20study) | Scripts to generate simulated datasets, fit the sIPM, evaluate model performance and reproduce all simulation results in the manuscript. |

## Installation

1. Run `packages_needed.R` to install the required CRAN and GitHub packages.
2. The BayesNSGP scripts need the development version of **BayesNSGP**. The release on CRAN does not yet include all the changes they use. `packages_needed.R` installs it, or you can install it directly:

   ```r
   remotes::install_github("danielturek/BayesNSGP", subdir = "BayesNSGP")
   ```

All scripts assume that the working directory is the root of this repository (the folder containing `Case Study` and `Simulation study`).

## Software

The nearest-neighbour Gaussian process (NNGP) used in the manuscript was first implemented as standalone R functions ([`Case Study/NNGP_functions.R`](Case%20Study/NNGP_functions.R)), and the manuscript results were produced with them.

These functions have since been developed, documented and tested as the R package [**BayesNSGP**](https://github.com/danielturek/BayesNSGP). It provides:

- neighbor construction,
- the NNGP density and simulation,
- a local-update MCMC sampler (`RW_NN_GP`),
- posterior prediction (`NNGP.pred`).

The package is described in Ketwaroo and Turek (submitted to the *Journal of Open Source Software*). A [reproducible vignette](https://danielturek.github.io/nngp/nngp_RW_sampler/demo.html) fits a
spatial Poisson generalised linear model with a latent NNGP field, walks through neighbor
construction, model specification, sampler assignment and prediction, and benchmarks the
available samplers against NIMBLE's defaults.

The Case Study folder contains, in addition to the original scripts, a re-run of the case study with BayesNSGP and a comparison of run time and posterior estimates with the original implementation (see [Re-running the case study with BayesNSGP](Case%20Study/README.md#re-running-the-case-study-with-bayesnsgp)). The original scripts and results are unchanged.

## Citation
 
> Ketwaroo, F. R., Muller, M. H., Saracco, J. F., & Schaub, M. (2026). An Integrated Population Model to Incorporate Spatio-Temporal Heterogeneity in Demographic Rates. *Methods in Ecology and Evolution*. <https://doi.org/10.1111/2041-210x.70454>


