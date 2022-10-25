# **Welcome to the SRIL34 wiki!**

This wiki describes the methods used to configure the SRIL34 model (physics only) and the SRIL34_ERSEM (passive tracers) configurations. 

The SRIL34 model domain is of 1/60th degree resolution, based on GEBCO bathymetry. 
It uses ERA5 forcing data and Copernicus (CMEMS) reanalysis data.  

The content of this wiki and the SRIL34 configuration are based on previous work on the [SANH model](https://github.com/NOC-MSM/SANH/wiki), and [SEAsia model](https://github.com/NOC-MSM/SEAsia). The method used for the domain generation follows that of [GCOMS1k](https://github.com/NOC-MSM/GCOMS1k/wiki/GCOMS1k-Domains). The SRIL34_FABM configuration coupled to one ERSEM module for passive tracers simulation mainly follows that of the [AMM7-NEMO4-FABM setup](https://github.com/dalepartridge/AMM7-NEMO4-FABM-setup), 
but using the [ERSEMyuti repository](https://github.com/yutiPML/ersem-yuti) (this is currently a private page, you may not have access. When a public repository is available the link will be updated), rather than standard ERSEM. 
 