Welcome to the feedback web app!

You will need to create a MYSQLi database with two tables (use UTF_8_general_ci) :

First table:   results / Table structure should be {
field: id, type: INT, length: 11, AUTO_INCREMENT
field: choice, type: TEXT
field: created_at, type: TIMESTAMP, default: CURRENT_TIMESTAMP
field: local_date, type: DATE
field: local_time, type: TIME
}

Second table: settings {
field: id, type INT, length: 11, AUTO_INCREMENT
field: question, type: TEXT, ALLOW_NULL

}

Second table:  settings


