A common use-case is displaying a report generated from test execution results. Laminar intentionally does not include such a feature (because that is a never-ending tunnel), but it is simple to add your own report generation scripts.

Some variations of the junit test xml format are supported by many test frameworks. [junit-bs-style.xsl](https://github.com/ohwgiles/laminar/blob/master/example-scripts/junit-bs-style.xsl) is an XSL stylesheet that transforms an XML file in this format to basic bootstrap-styled HTML.

[example-scripts/format-test-results](https://github.com/ohwgiles/laminar/blob/master/example-scripts/format-test-results) is a simple bash script that runs the XSLT transform and adds a header with the `$lJobName` and `$lBuildNum` environment variables.

In your job's `$JOB/run` or `$JOB/after` script, simply execute

    format-test-results test_detail.xml > $lArchive/TestReport

(replacing test_detail.xml with the XML file produced in your test run)

Then in the web frontend on the job results page, "TestReport" will appear as a link to your generated HTML file