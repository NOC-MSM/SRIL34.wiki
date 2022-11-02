<!-- WIKIDOC CONFIG
--filename documentation.pdf
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--footer-font-name Verdana
--footer-font-size 6
WIKIDOC CONFIG -->

<!-- WIKIDOC HTMLHEAD
<html>
 <head>
  <STYLE type='text/css'>
        html { font-family: Verdana, Geneva, sans-serif; font-size: 13px; }
        .covertitle { padding-top: 40%; text-align: right; font-size: 40px; }
        .generated { font-size: 12px; }

        table { border-collapse: collapse;  margin: 1em auto 1em auto; width: 90%; border: 1px solid #ccc; }
        tr td:first-child { border-right: 1px solid #ccc; width: 2.5cm !important;  }
        table tr:first-child { background-color: #ddd; }
        table td { font-family: Verdana,Geneva,sans-serif; font-size: 8pt; vertical-align: top; padding: 5px; }

        h1 { page-break-before: always; font-size: 26.6px; }
        h2 { margin-top: 3ex; font-size: 20px; }
        h3 { margin-top: 3ex; 13.3px}

        .breakbefore { page-break-before: always; }
        .wiki_only { display: none; }
  </STYLE>
 </head>
 <body>
WIKIDOC HTMLHEAD -->

<!-- WIKIDOC HTMLFOOT
 </body>
</html>
WIKIDOC HTMLFOOT -->

<!-- WIKIDOC COVER
<div class='covertitle'><b>SRIL34</b>/div>
WIKIDOC COVER -->

<!-- end of wikidoc config section -->

# **Welcome to the SRIL34 wiki!**

This wiki describes the methods used to configure the SRIL34 model (physics only) and the SRIL34_ERSEM (passive tracers) configurations. 

The SRIL34 model domain is of 1/60th degree resolution, based on GEBCO bathymetry. 
It uses ERA5 forcing data and Copernicus (CMEMS) reanalysis data.  

The content of this wiki and the SRIL34 configuration are based on previous work on the [SANH model](https://github.com/NOC-MSM/SANH/wiki), and [SEAsia model](https://github.com/NOC-MSM/SEAsia). The method used for the domain generation follows that of [GCOMS1k](https://github.com/NOC-MSM/GCOMS1k/wiki/GCOMS1k-Domains). The SRIL34_FABM configuration coupled to one ERSEM module for passive tracers simulation mainly follows that of the [AMM7-NEMO4-FABM setup](https://github.com/dalepartridge/AMM7-NEMO4-FABM-setup), 
but using the [ERSEMyuti repository](https://github.com/yutiPML/ersem-yuti) (this is currently a private page, you may not have access. When a public repository is available the link will be updated), rather than standard ERSEM. 
 
