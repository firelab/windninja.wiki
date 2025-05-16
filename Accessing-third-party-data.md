Some data sources require an API key to access their datasets and have restrictions on download limits. For this reason, we do not give out the WindNinja keys for third-party data access. Developers will need to generate and supply their own keys for use in custom builds of WindNinja (e.g., builds that are not supplied by the Missoula Fire Sciences Laboratory).

## World SRTM Data - OpenTopography Data Access
World SRTM data are downloaded from OpenTopography. Go to https://opentopography.org/ and create an account. Then go to https://portal.opentopography.org/myopentopo to request an API key. This API key can be supplied to WindNinja via one of the following environment variables `NINJA_CLI_SRTM_API_KEY`, `NINJA_GUI_SRTM_API_KEY`, or `CUSTOM_SRTM_API_KEY`. The `NINJA_CLI_SRTM_API_KEY` and `NINJA_GUI_SRTM_API_KEY` are used to differentiate between CLI and GUI runs. If `CUSTOM_SRTM_API_KEY` is defined it will override `NINJA_CLI_SRTM_API_KEY` and `NINJA_GUI_SRTM_API_KEY`.

## Google Cloud Platform - Pastcast Data Access
HRRR Pastcasts are download from the Google Cloud Platform. Go to https://console.cloud.google.com/apis/credentials?hl=en&inv=1&invt=Abxktg&project=cedar-network-456116-t6 using your google account. Then, click **Create Credentials** and create a **Service Account**. Select the service account and click the tab **Keys**. Create a new Key in **JSON format**. Once the JSON has downloaded, run this command to extract the private key `cat filename.json | jq -r '.private_key' > private_key.pem`. Set environment variables `GS_OAUTH2_PRIVATE_KEY_FILE` and `GS_OAUTH2_CLIENT_EMAIL` to the service account .pem file and email, respectively. 


## Synoptic Weather Station Data Access

