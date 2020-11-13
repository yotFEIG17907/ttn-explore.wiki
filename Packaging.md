ttn-explore defines the db models, pulls messages from MQTT and saves to the database. There is another project that makes this data available  as JSON Datasource for Grafana. It needs to use the same model classes. So the goal is to create a package (a source distribution) that can be pulled into the other project as a dependency; and which will pull in the tan-explore dependencies as well.

1. Create setup.py using Tools->Create setup.py
2. Edit this to add license and so on; also the long description from the README.md file.
3. The file was made in the src directory at first but then it couldn't find README.md and the src directory was also in the wrong place, don't know how it ended up under the src folder; I moved it up one level to the ttn folder; then it worked.
4. Created the gz file in ttn/dist using Tools->Run setup.py and picking sdist.

Start again. Didn't want a source distribution. I want a Wheel file with a list of the requirements; I made a requirements.txt file using Tools->Sync Requirements

Then I added install_requires to setup.py but loaded the dependencies from the requirements.txt file. Then made a wheel using Tools->bidet-wheel and told it to be put into the list folder (same place as before).

In the other project, I couldn't figure out how to use the IDE package manager (the Preferences->Python Interpreter) to pull in a local wheel file; since it isn't in the "defaults" repositories. So instead I opened a terminal window (by clicking on the terminal menu item at bottom of IDE); this opens a window which has the conda environment active; then I was able to use pip to install directly from the wheel file like this:
<code>pip install kam_ttn_explore-1.0-py3-none-any.whl</code>

And I could see that it pulled in the ttn-explore package and all its dependences; e.g. SQLAlchemy and all. And when it was done "pip list" showed that the new stuff was there. Then, after some period of time the errors in the source files resolved themselves as the IDE found the previously missing imports. It wasn't immediate, took 10 or 20 seconds, I was poking around in the project explorer panel, don't know if that triggered it to re-assess or the IDE just noticed the new dependencies itself; will check for this next time.

The setup.py looks like this;

<pre>
from setuptools import setup

with open("README.md", "r") as fh:
    long_description = fh.read()

with open('requirements.txt') as f:
    required = f.read().splitlines()

setup(
    name='kam-ttn-explore',
    version='1.0',
    packages=['utils', 'models', 'sensors'],
    package_dir={'': 'src'},
    url='https://github.com/yotFEIG17907/ttn-explore',
    author='kam',
    author_email='kamstdby@comcast.net',
    description='Grabs sensor data from TTN via MQTT',
    long_description = long_description,
    long_description_content_type  = "text/markdown",
    classifiers=[
        "Programming Language :: Python :: 3",
        "License :: OSI Approved :: GNU Public License",
        "Operating System :: OS Independent",
    ],
    python_requires='>=3.7',
    install_requires=required
)
</pre>

And requirements.txt looks like this, pandas and matplotlib are in there because of an early attempt to plot the sensor events. Not sure how to automatically remove dependencies that are no longer needed. (I could of course simply remove them from requirements.txt but I really want to remove them from the environment).

<pre>
python-dateutil==2.8.1
sqlalchemy==1.3.19
paho-mqtt==1.5.1
ttn==2.1.5
pandas==1.1.3
matplotlib==3.3.2
setuptools==49.6.0
pytest==6.1.1
</pre>