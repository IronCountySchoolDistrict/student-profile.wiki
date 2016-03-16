This project utilizes a number of [PowerQueries](https://support.powerschool.com/developer/#/page/powerqueries) to access data stored in PowerSchool. Some of these data queries include a [subquery](http://www.techonthenet.com/oracle/subqueries.php), which allows for more dynamic data access. However, this technique confuses PowerSchool's authorization checks because the subquery table is not recognized as a table in the Oracle database, which prevents PowerSchool from verifying that all columns accessed within the PowerQuery were authorized within the `plugin.xml`'s [`<access_request>`](https://support.powerschool.com/developer/#/page/plugin-xml) tag. This method acts as a workaround for this check.

## Example

Let's say we have the following query that calculates GPA score for each `grade` in the `PGFinalGrades` table. Notice the subquery below has an alias `gpas` assigned to it, and one of the columns that is part of the `SELECT` statement is `gpaScore`. 

```
SELECT
    pgfinalgrades.finalgradename as description,
    round(sum(pgfinalgrades.gpaScore) / count(pgfinalgrades.gpaScore), 2) as name
FROM (SELECT
        id,
        grade,
        studentid,
        sectionid,
        finalgradename,
        CASE grade
        WHEN 'A+'
            THEN 4
        WHEN 'A'
            THEN 4
        WHEN 'A-'
            THEN 3.7
        WHEN 'B+'
            THEN 3.3
        WHEN 'B'
            THEN 3
        WHEN 'B-'
            THEN 2.7
        WHEN 'C+'
            THEN 2.3
        WHEN 'C'
            THEN 2
        WHEN 'C-'
            THEN 1.7
        WHEN 'D+'
            THEN 1.3
        WHEN 'D'
            THEN 1
        WHEN 'D-'
            THEN 0.7
        WHEN 'F'
            THEN 0
        ELSE NULL END gpaScore
        FROM pgfinalgrades) gpas
    JOIN sections ON pgfinalgrades.sectionid = sections.id
    JOIN courses ON courses.course_number = sections.course_number
    JOIN terms ON terms.id = sections.termid
WHERE pgfinalgrades.studentid = (select id from students where dcid=:students_dcid) AND
        AND terms.yearid = :yearid
GROUP BY terms.yearid, pgfinalgrades.finalgradename
ORDER BY finalgradename
```

PowerSchool will prevent this query from being activated in a plugin because it cannot find the Oracle table `gpas`, or a column called `gpaScore` because PowerSchool assumes every table and column will be an existing table/column and doesn't account for aliases assigned to subqueries. Because of this oversight, you'll need to alias the tables and columns in your subquery to match one of the existing tables/columns in the Oracle database. To fix the query above, we should change `gpa` to one of PowerSchool's Oracle tables, and since `PGFinalGrades` is the only table queried in the subquery, I think that will work well. `points` is a field in the `PGFinalGrades` table, so aliasing the `gpaScore` column to `points` will work as well because it's a `PGFinalGrades` column that is not present in the `SELECT` statement.

```
SELECT
    pgfinalgrades.finalgradename,
    round(sum(pgfinalgrades.points) / count(pgfinalgrades.points), 2)
FROM (SELECT
        id,
        grade,
        studentid,
        sectionid,
        finalgradename,
        CASE grade
        WHEN 'A+'
            THEN 4
        WHEN 'A'
            THEN 4
        WHEN 'A-'
            THEN 3.7
        WHEN 'B+'
            THEN 3.3
        WHEN 'B'
            THEN 3
        WHEN 'B-'
            THEN 2.7
        WHEN 'C+'
            THEN 2.3
        WHEN 'C'
            THEN 2
        WHEN 'C-'
            THEN 1.7
        WHEN 'D+'
            THEN 1.3
        WHEN 'D'
            THEN 1
        WHEN 'D-'
            THEN 0.7
        WHEN 'F'
            THEN 0
        ELSE NULL END points
        FROM pgfinalgrades) pgfinalgrades
    JOIN sections ON pgfinalgrades.sectionid = sections.id
    JOIN courses ON courses.course_number = sections.course_number
    JOIN terms ON terms.id = sections.termid
WHERE pgfinalgrades.studentid = (select id from students where dcid=:students_dcid) AND
        AND terms.yearid = :yearid
GROUP BY terms.yearid, pgfinalgrades.finalgradename
ORDER BY finalgradename
```