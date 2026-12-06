# BMI Calculator with MySQL History

An Indonesian-language web app that calculates body mass index from height and weight. The JavaScript interface uses PHP to save, list, and delete named BMI records in MySQL.

## Run locally

Use PHP with `pdo_mysql` and a MySQL database. Set your local connection details in `config.php`, which also contains the `bmi_records` table definition. If the database already exists, create the table from that definition before using the app.

Serve the repository root with a PHP-enabled web server and open `index.html` through that server. Use synthetic records for local testing: the stored history includes names, ages, and measurements, and the app does not require sign-in to view it.
