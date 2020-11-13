ttn-explore defines the db models, pulls messages from MQTT and saves to the database. There is another project that makes this data available  as JSON Datasource for Grafana. It needs to use the same model classes. So the goal is to create a package (a source distribution) that can be pulled into the other project as a dependency; and which will pull in the tan-explore dependencies as well.

1. Create setup.py using Tools->Create setup.py
2. Edit this to add license and so on; also the long description from the README.md file.
3. The file was made in the src directory at first but then it couldn't find README.md and the src directory was also in the wrong place, don't know how it ended up under the src folder; I moved it up one level to the ttn folder; then it worked.
4. Created the gz file in ttn/dist using Tools->Run setup.py and picking sdist.

Step 5 is to pull this into the other project and see if it works.