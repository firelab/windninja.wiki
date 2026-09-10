1. Create release branch (if needed). 
2. Update the VERSION.md and NEWS.md files. 
3. Create annotated tag (see annotated tag section [here](https://git-scm.com/book/en/v2/Git-Basics-Tagging)).
4. Submit DigiCert production certificate to be an allowed indicator (needed if certificate is new).
5. Build Windows .exes and sign all .exes with DigiCert production certificate (OpenFOAM, GUI, CLI, etc).
6. Build Windows installer and sign with DigiCert production certificate
7. Repeat 5 and 6 for a debug installer (CONSOLE_ENABLE=ON). Needed for investigation of user bugs after release. 
7. Create the Release on GitHub (should appear [here](https://zenodo.org/badge/latestdoi/21244/firelab/windninja)). Attach the release installer along with the source code (for users unable to access official site).
8. Submit installer to the CIO via Service Now (for CyberArk rule implementation)
9. Update firelab site with installer (see [here](https://research.fs.usda.gov/firelab/products/dataandtools/windninja))
10. Install and test release installer uploaded to firelab site. 
11. Install the new version for WindNinja Mobile (if appropriate).
12. Update the version on the phone home server. 
13. Send out the release email. 