# Big Data Connector Learner
Helps in connecting with Big Data (Not Hadoop, but the actual data source) Using REST (currently only supported).

# Design
Connect to Data  and then query and convert to Pandas Data Frame

# Usage
python bigdata_connector_learner\main.py $verb $url $body <br/>

$verb is get or post (capital does matter) <br/>
$url is the url which gives response <br/>
$body is the body of the request <br/>

# Requirements
conda config --add channels conda-forge <br/>
conda config --set channel_priority strict <br/>

conda install --file requirements.txt <br/>



