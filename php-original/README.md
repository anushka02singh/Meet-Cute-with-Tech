# Original PHP / MySQL version

These are the server-side files from the original course submission:

- `tools-survey.php` renders the survey form
- `submit.php` validates the POST data and saves it with a prepared statement
- `results.php` reads SUM/AVG per tool from the `info_tech_feedback` MySQL table

GitHub Pages cannot run PHP, so the live site uses `tools-survey.html` and
`results.html` in the repo root, which store responses in the visitor's browser
(localStorage) instead. To run the PHP version, use a PHP + MySQL host and
create a `config.php` that defines `$conn` (a `mysqli` connection). Never commit
real credentials.
