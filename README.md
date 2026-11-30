# Kundecenter NU – version 1

## Før du publicerer
Portalen er offentlig, også JSON-filen og GitHub-historikken. Brug kun oplysninger godkendt til offentlig adgang. Undlad personoplysninger, ferieplaner med navne, interne systemlinks og fortrolige drifts- eller kampagneoplysninger. Eksempeldata er fiktive. GitHub Pages har brugsbegrænsninger; afklar virksomhedens brug med IT og GitHubs vilkår.

## Opsætning
1. Opret et offentligt repository med navnet `kundecenter-nu` på GitHub (virksomhedens godkendte konto).
2. Upload alle filer i denne mappe til roden af repositoryet via Add file > Upload files. Commit til main.
3. Rediger config.js: erstat DIT-GITHUB-NAVN med kontoens eller organisationens navn. Tilpas repo og branch om nødvendigt. Commit.
4. Settings > Pages > Build and deployment > Deploy from a branch > main > / (root) > Save. Vent på publicering. GitHub viser linket under Pages.
5. Del forsidelinket med medarbejderne. Administratorlinket findes nederst.
6. Giv Kenneth en GitHub-konto med skriverettighed til repositoryet. Han opretter en fine-grained personal access token i Settings > Developer settings > Personal access tokens > Fine-grained tokens. Vælg kun dette repository, kort udløb og Contents: Read and write. Organisationen kan kræve godkendelse. Tokenen må aldrig deles eller lægges i kode. Brug en adgangskodeadministrator.
7. Kenneth åbner Administration, redigerer felterne, indtaster sin token og trykker Gem og publicer. Tokenen gemmes ikke i browserlager eller kode og fjernes fra feltet efter succes. GitHub Pages kan bruge nogle minutter på at publicere. Forsiden kontrollerer for ændringer hvert minut.

## Test lokalt
Kør `python -m http.server 8000` i mappen og åbn http://localhost:8000. Forhåndsvisning kræver JavaScript. Publicering kræver et rigtigt repository og en gyldig token. Brug ikke en token på en ukendt eller ændret kopi af siden.

## Begrænsninger
Administrationens formular er offentlig, men GitHub håndhæver skriverettigheder. Der er ikke et særskilt login eller en database. GitHub bevarer commit-historik. Tokenbaseret publicering er en enkel første version, ikke en fuld CMS-loginløsning. En token med Contents-skriverettighed kan ændre andre filer i samme repository, så hold det isoleret og begræns adgangen. Ved samtidige ændringer afvises publicering. Publicering er ikke øjeblikkelig. Produktionsopsætning og faktisk GitHub-publicering skal testes efter upload.
