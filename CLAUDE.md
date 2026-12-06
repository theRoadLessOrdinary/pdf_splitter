
## Notes copied from Claude memory (2026-12-06)

## project_pdf_splitter

Ported 2026-10-02 from `8TB-DRIVE/seamlyne-com/site/catalog/admin/PDF_Split` (index.ph_, Windows e:/inetpub paths; identical code copy in `8TB-DRIVE/Seamlyne/seamlyne-com/...`, minus todo/).
- Live: `~/helio/seamlyne.com/pdf_splitter/` = https://seamlyne.com/pdf_splitter/, self-contained (bundled vendor/fpdf182 from seamlyne catalog/common, vendor/FPDI-2.6.1 from seamlyne-com/includeFiles-php; nothing in Seamlyne core touched). Includes the 47 visitor-uploaded PDFs in todo/.
- Repo: /media/william/8TB-DRIVE/Projects-claude/pdf_splitter, public github theRoadLessOrdinary/pdf_splitter (3a276bc). todo/ contents, usage.txt, preview.png (a customer's "Robert Lee V2" pattern) and Untitled.png (unused folder icon) deliberately NOT in repo, per user.
- Changes from original: own `?cmd=upload` handler replaces old catalog/upload/uploadExec.php (PDF only, %PDF- magic check, 5MB, returns stored name); `src` is basename-only inside todo/; removed a Dealertrack secret key that sat in a code comment; .htaccess denies todo/ cls/ vendor/ tpl/ usage.txt.
- Limit: only PDF <=1.4 (FPDI free parser), same as original; 1.5+ files with object streams fatal-error.
- rclone mount (`--vfs-cache-mode writes`) does NOT show files the server writes (uploads, usage.txt); use `rclone lsf/cat heliohost:seamlyne.com/...` directly.


## Index summary (moved from MEMORY.md 2026-10-08)

PDF Tiler ported to Linux 2026-10-02: live seamlyne.com/pdf_splitter/, public repo theRoadLessOrdinary/pdf_splitter (uploads excluded)

## 2026-11-16 exposure fix
- Uploads and the visitor log moved OUT of the web root: index.php DATA_DIR = dirname(__DIR__, 2) . '/seamlyne-private/pdf_splitter' (todo/ and usage.txt there). Old pdf_splitter/todo and logs folders removed from the live site. The 49 old uploads moved along; local backup in ~/backups/exposure-fix-20261116/seamlyne/.
- Why: the old .htaccess blocks (RewriteRule, <Files>) never worked there; todo PDFs and usage.txt were downloadable. Now pdf_splitter/.htaccess is just Options -Indexes; cls/, vendor/, tpl/ have their own "Require all denied".
- Repo changes (index.php, .htaccess, .gitignore, cls/vendor/tpl .htaccess) are NOT committed yet.
