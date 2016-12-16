The integration dashboard is designed to parse the latest rspec results (formatted in json) and display the results in an easy to read dashboard.

After installing the dashboard, send your results.json file to the /rspec endpoint.

To generate a results.json file, run your rspecs with the following command:

    bundle exec rspec spec --format json --out results.json
