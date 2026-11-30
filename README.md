# HerbaDex Mindanao
*Discovering the Healing Heritage of Mindanao.*

GROUP 1: TORAKS | BSIT 2D
ARABEJO III, PEDRO B.
BAUTISTA, NEO JAMES M.
JUNTILLA, REZAN
LAWAS, MCLINDY YVES M.
LIMOCON, TRACY JAMES
QUIBLAT, PAT LOUISE
SALVANA, ZHANTER

PHP + MySQL educational field guide: 20 medicinal plants with Mindanao records, six tables, admin dashboard.

## How to use and Install on XAMPP 
1. Extract so the folder is `C:\xampp\htdocs\herbadex-mindanao` (macOS: `/Applications/XAMPP/htdocs/`).
2. In the XAMPP Control Panel start **Apache** and **MySQL**.
3. Open <http://localhost/phpmyadmin → **Import** → choose `database/herbadex.sql` → **Import**.
   It creates the `herbadex` database. **Re-importing erases your edits** (it drops the six tables).
4. Open <http://localhost/herbadex-mindanao

## Admin 
- URL: <http://localhost/herbadex-mindanao/admin/login.php
- Username: `TORAKS`
- Password: `ARABEJO!`

## MENU PAGE
HOME: <http://localhost/herbadex-mindanao/index.php
EXPLORE: <http://localhost/herbadex-mindanao/explore.php
FAMILIES: <http://localhost/herbadex-mindanao/families.php
DISTRIBUTION: <http://localhost/herbadex-mindanao/explore.php
ABOUT: <http://localhost/herbadex-mindanao/about.php
SOURCES: <http://localhost/herbadex-mindanao/sources.php
RANDOM PLANT: <http://localhost/herbadex-mindanao/plant.php?id=3


Change it before publishing online: run `php -r "echo password_hash('NewPassword', PASSWORD_DEFAULT);"` and paste the result into `ADMIN_HASH` in `config.php`.
The login is kept in `config.php` so the database has exactly the six required tables.

Credits, licenses and source links are saved automatically. You can also upload your own images in the plant edit form.
If Windows reports an SSL certificate error, set `curl.cainfo` in `php.ini` to a CA bundle, or upload manually.

## Internet use
Bootstrap 5 and Google Fonts load from CDNs. The site has its own stylesheet and stays usable offline.

## Database
`family`, `conservation_status`, `species`, `local_name`, `region`, `species_region`. Diagram: `docs/ERD.png`.
`species.safety_note` was added to hold warnings. `species_region` also stores province, locality and the reference for each record.
`species.source` holds one reference per line.

## What was tested
- PHP syntax check, public pages, search/filters, admin login, add/edit/delete, form-token rejection and logout were run with PHP 8.3 against a **temporary SQLite copy** of the data.
- **Not tested:** a real MySQL/XAMPP import, the live Wikimedia photo fetch, image upload through the browser form, and loading of CDN assets.

## Research limits: check before submitting
- Records come from field studies (see the Sources page) read through web retrieval; spot-check entries against the originals.
- The 15 starting species match the review's most-cited table. The review's supplementary species list was not checked for the five additions
  (Momordica, Peperomia, Senna alata, Moringa, Chromolaena).
- **Zamboanga Peninsula** records rest only on the Tausug study in Isabela City, which is titled "Isabela City, Basilan" (the city belongs to Region IX).
  **BARMM** records rest only on the Simunul, Tawi-Tawi study.
- Mamanwa records cover Surigao del Norte and Agusan del Norte jointly.
- Ozamis records use only species named in that paper's most-used list.
- Local names are labelled by community; the language of each name was not independently verified.
- Author names for the Simunul study and the year of the Sarangani study were not confirmed.
- Conservation status is filled only for guava and malunggay (from Wikipedia, a secondary source); confirm on the IUCN Red List.
- Endemic status is "Not verified" for several species.
- Descriptions were written for this project, partly from general botanical knowledge. StuartXchange was consulted for only some species.
- Co's Digital Flora and DENR-BMB were not consulted.
- The distribution map is schematic, not a boundary map.
- Visual reference site (Expedition PH) could not be opened; the design follows your colour and style brief.
- "PIT Philippine Biodiversity Database requirements" beyond your brief were not available; check them with your instructor.

## Not medical advice
All uses are traditional or folkloric records.
