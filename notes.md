# Lab 9 notes

## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array?
It leaves a gap in the numeric keys without renumbering them (e.g. removing index 1 leaves keys 0 and 2).
2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list?
array_filter preserves the original array keys of the matching elements. Wrapping the result in array_values() reindexes it into a fresh 0 based list.
3. What is the PHP equivalent of JavaScript's map, filter and reduce?
array_map(), array_filter(), and array_reduce().
4. What does usort need as its second argument, and what does <=> return?
It needs a comparison callback function taking two elements. The spaceship operator (<=>) returns -1 if the left is less than the right, 0 if equal, and 1 if greater.
5. Why is an array of records the same shape as JSON?
An indexed array of associative arrays maps directly to a JSON array of objects when decoded with json_decode(..., true).

## Task 2: storage
1. What does LOCK_EX do and why does a web application need it?
LOCK_EX acquires an exclusive lock on the file during writing, ensuring only one PHP request writes at a time so simultaneous requests do not corrupt the file.
2. What does loadEvents return when the file is damaged? Why not let the error show?
It catches JsonException and returns an empty array ([]). Showing raw errors exposes internal server paths and crashes the page for visitors.
3. Why is the data folder blocked with .htaccess?
To stop visitors from downloading data/events.json directly via their browser, while still allowing PHP to read it from disk.
4. What did the test page print for each row?
Normal: 6, 7, yes, 7, yes, yes, 6. Damaged/Missing file: 0, 1, yes, 1, yes, yes, 0.
5. What would happen to the data if two visitors saved at the same instant without a lock?
Their writes could overlap, resulting in truncated, mixed-up, or corrupted JSON that fails to parse.

## Task 3: list
| Address | Events shown |
| --- | --- |
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 3 |
| category=Talk&when=past | 0 |

1. What does `use ($category, $when, $q, $today)` do in the filter function?
It imports those outer variables into the anonymous closure's scope so the filter callback can read them.
2. Why is the date compared as a string ("2027-01-12" < "2027-02-01") and why does this work?
Because ISO-8601 format (YYYY-MM-DD) orders year, month, and day from largest to smallest unit, so alphabetical string comparison matches chronological order.
3. Why are the flash messages looked up in an array instead of printed?
Printing raw $_GET["msg"] allows attackers to craft links that inject arbitrary text or HTML/XSS into the page; a whitelist ensures only approved messages appear.
4. Which array functions calculate the statistics?
count(), array_filter(), array_sum(), array_column(), and array_count_values().

## Task 4: add
1. What is Post-Redirect-Get and which problem does it solve?
It answers a successful POST request with a redirect to a GET page so pressing F5 reloads the harmless GET request instead of resubmitting the form and creating duplicates.
2. Which function validated the seats? What does it return for "ten"?
filter_var() with FILTER_VALIDATE_INT. It returns false for "ten".
3. How is the date validated (two checks)?
First it checks that the string parses into a real calendar date matching YYYY-MM-DD (DateTimeImmutable::createFromFormat), and second it checks that the date is not before today.
4. What was the message when I changed the category value in DevTools?
"Choose a category from the list."
5. Where should text be escaped: when it is saved or when it is printed? Why?
When it is printed. Storing raw data keeps the stored values accurate (e.g., for CSV or JSON export), while escaping on output protects HTML contexts against XSS.

## Task 5: delete and export
| Address | Status | What the page shows |
| --- | --- | --- |
| events.php | 200 | The events list page |
| delete.php (typed in the address bar) | 405 | "405 Method Not Allowed: use the Delete button on the events page." |
| nonexistent.php | 404 | Apache Not Found error page |
| data/events.json | 403 | Apache Forbidden error page |
| export.php | 200 | Downloads events-YYYY-MM-DD.csv |

1. Why must delete use POST?
GET links can be triggered accidentally by browser prefetching, search crawlers, or malicious embedded tags; state-changing actions must require POST.
2. What do the two headers in export.php do?
Content-Type tells the browser the data is UTF-8 CSV, and Content-Disposition: attachment forces a file download with the given filename instead of displaying text in the tab.
3. Why does delete.php use basename() before unlink()?
It strips directory traversal sequences (like ../) so an attacker cannot trick the script into deleting files outside the uploads folder.
4. What does fputcsv do for a value that contains a comma?
It automatically wraps that field in double quotes so spreadsheets keep it inside a single column.

## Task 6: upload
| Test | Result |
| --- | --- |
| Normal PNG | Saved with random filename and thumbnail displayed |
| File over 1 MB | Rejected: "The poster must be smaller than 1 MB." |
| fake.jpg (really text) | Rejected: "The poster must be a real JPG, PNG or WEBP image." |
| shell.png (really PHP) | Rejected: "The poster must be a real JPG, PNG or WEBP image." |

1. Why is the real type checked with finfo and not with the file name or the browser's type?
File extensions and browser-supplied MIME types can be trivially spoofed by renaming a malicious script, whereas finfo inspects the actual file content bytes.
2. Why does the file get a random name?
It prevents path traversal attacks and stops uploaded files from overwriting existing files in the uploads folder.
3. What does .htaccess in uploads protect against?
It blocks execution of PHP scripts (.php, .phtml, .phar) inside uploads and disables directory listing (Options -Indexes).
4. Which PHP settings limit upload size? (Search upload_max_filesize in php.ini.)
upload_max_filesize and post_max_size in php.ini.

## Task 7: attack table
| # | What I did | What happened | Code that stopped it |
| --- | --- | --- | --- |
| 1 | Added an event with title `<img src=x onerror=alert(1)>` | Displayed as literal text, no alert ran | `e($ev["title"])` using `htmlspecialchars()` in `events.php` and `textContent` in `live.html` |
| 2 | Opened `events.php?q=<script>alert(1)</script>` | Displayed literally inside the search box, no script ran | `value="<?= e($q) ?>"` in `events.php` |
| 3 | Opened `delete.php` directly in the browser address bar | Returned HTTP 405 Method Not Allowed, nothing deleted | `if ($_SERVER["REQUEST_METHOD"] !== "POST")` in `delete.php` |
| 4 | Changed hidden `id` to `abc` via DevTools and clicked Delete | Redirected to `events.php?msg=notfound`, nothing deleted | `filter_var($_POST["id"] ?? "", FILTER_VALIDATE_INT)` in `delete.php` |
| 5 | Uploaded an image larger than 1 MB | Rejected with size error message, nothing saved | `elseif ($file["size"] > 1_000_000)` in `add.php` |
| 6 | Uploaded a `.txt` file renamed to `.png` | Rejected with real image error message, nothing saved | `(new finfo(FILEINFO_MIME_TYPE))->file(...)` and `getimagesize(...)` in `add.php` |
| 7 | Opened `data/events.json` and `uploads/` in the browser | Returned 403 Forbidden for both | `Require all denied` in `data/.htaccess` and `Options -Indexes` in `uploads/.htaccess` |
| 8 | Opened `api/events.php?id=1%20OR%201=1` | Returned HTTP 404 with `{"error":"Event not found"}` | `filter_var($_GET["id"], FILTER_VALIDATE_INT)` in `api/events.php` |

Something I would still improve (hint: CSRF tokens for forms, login for the admin pages, a real database): Add authentication/login so only authorized admins can add or delete events, add CSRF tokens to POST forms (`add.php` and `delete.php`), and migrate from a JSON file to a MySQL database.
