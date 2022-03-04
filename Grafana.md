# MONITORING Photon WITH INFLUXDB AND GRAFANA

This tutorial will help you set up monitoring for your Photon node so you can better understand its performance and identify potential problems.

## PREREQUISITES

* You should already be [running an instance of Photon](https://github.com/TechPay-io/go-photon/wiki/Running-an-instance-of-Photon).
* Most of the steps and examples are for linux environment, basic terminal knowledge will be helpful

## MONITORING STACK

An Photon client collects lots of data which can be read in the form of a chronological database. To make monitoring easier, you can feed this into data visualisation software. There are multiple options available:

* [Prometheus](https://prometheus.io/) (pull model)
* [InfluxDB](https://www.influxdata.com/get-influxdb/) (push model)
* [Telegraf](https://www.influxdata.com/get-influxdb/)
* [Grafana](https://www.grafana.com/)
* [Datadog](https://www.datadoghq.com/)
* [Chronograf](https://www.influxdata.com/time-series-platform/chronograf/)

In this tutorial, we'll set up your Photon client to push data to InfluxDB to create a database and Grafana to create a graph visualisation of the data. Doing it manually will help you understand the process better, alter it, and deploy in different environments.

## SETTING UP INFLUXDB

First, let's download and install InfluxDB. Various download options can be found at [Influxdata release page](https://portal.influxdata.com/downloads/). Pick the one that suits your environment. You can also install it from a repository. For example in Debian 10.4 based distribution:

`$ sudo apt update -y && sudo apt upgrade -y`
`$ sudo apt install curl`
`$ curl -s https://repos.influxdata.com/influxdb.key | sudo apt-key add -`
`$ source /etc/os-release`
`$ echo "deb https://repos.influxdata.com/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/influxdb.list`
`$ sudo apt-get install influxdb -y`
`$ sudo systemctl unmask influxdb.service`
`$ sudo systemctl enable influxdb`
`$ sudo systemctl start influxdb`
`$ sudo apt install influxdb-client`

After successfully installing InfluxDB, make sure it's running on background. By default, it is reachable at localhost:8086. Before using influx client, you have to create new user with admin privileges. This user will serve for high level management, creating databases and users.

`curl -XPOST "http://localhost:8086/query" --data-urlencode "q=CREATE USER techpay WITH PASSWORD 'techpay' WITH ALL PRIVILEGES"`

Now you can use influx client to enter [influxDB shell](https://docs.influxdata.com/influxdb/v1.8/tools/shell/) with this user.

`$ influx -username 'techpay' -password 'techpay'`

Directly communicating with InfluxDB in its shell, you can create database and user for photon metrics.

`create database photon`

Verify created entries with:

`show databases`
`show users`

You cam leave InfluxDB shell by input exit into the command.

InfluxDB is running and configured to store metrics from Photon.

## PREPARING Photon

After setting up database, we need to enable metrics collection in Photon. Pay attention to METRICS AND STATS OPTIONS in photon --help. Multiple options can be found there, in this case we want Photon to push data into InfluxDB. Basic setup specifies endpoint where InfluxDB is reachable and authentication for the database.

`nohup ./build/photon --genesis mainnet.g --metrics --metrics.influxdb --metrics.influxdb.database "photon" --metrics.influxdb.username "techpay" --metrics.influxdb.password "techpay" &`

You can verify that Photon is successfully pushing data, for instance by listing metrics in database. In InfluxDB shell:

`use photon`
`show measurements`

## SETTING UP GRAFANA

Next step is installing Grafana which will interpret data graphically. Follow installation process for your environment in Grafana documentation. Make sure to install OSS version if you don't want otherwise. Example installation steps for Debian 10.4 distributions using repository:

`$ curl -tlsv1.3 --proto =https -sL https://packages.grafana.com/gpg.key | sudo apt-key add -``
`$ echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list``
`$ sudo apt update``
`$ sudo apt install grafana``
`$ sudo systemctl enable grafana-server``
`$ sudo systemctl start grafana-server``

When you've got Grafana running, it should be reachable at localhost:3000. Use your preferred browser to access this path, then login with the default credentials (user: admin and password: admin). When prompted, change the default password and save.

<img width="1108" alt="grafana_login" src="https://user-images.githubusercontent.com/81007128/156762758-e8ed1535-0db6-4066-9fce-e855828e6b17.png">

You will be redirected to the Grafana home page. First, set up your source data. Click on the configuration icon in the left bar and select "Data sources".

<img width="833" alt="grafana_datasource" src="https://user-images.githubusercontent.com/81007128/156762860-9e7540b6-b5f1-4e56-9bfb-7ce2b7e6bcb4.png">

If there aren't any data sources created yet, click on [Add data source] to define one.

For this setup, select "InfluxDB" and proceed.

Data source configuration is pretty straight forward if you are running tools on the same machine. You need to set the InfluxDB address and details for accessing the database. Refer to the picture below.

<img width="1209" alt="grafana_influxdb_settings" src="https://user-images.githubusercontent.com/81007128/156762255-e06800d1-e425-4ea6-8319-269274145492.png">

If everything is complete and InfluxDB is reachable, click on [Save and test] and wait for the confirmation to pop up.

Grafana is now set up to read data from InfluxDB. Now you need to create a dashboard which will interpret and display it. Dashboards properties are encoded in JSON files which can be created by anybody and easily imported. On the left bar, click on [Import].

<img width="897" alt="grafana_import" src="https://user-images.githubusercontent.com/81007128/156762566-f8b03e25-118a-4518-b308-f40518549e37.png">



For a Photon monitoring dashboard, you can download the built-in JSON template and upload it in the "Import page" in Grafana. After saving the dashboard:

We can modify your dashboards. Each panel can be edited, moved, removed or added. You can change your configurations. It's up to you! To learn more about how dashboards work, refer to [Grafana's documentation](https://grafana.com/docs/grafana/latest/dashboards/). You might also be interested in [Alerting](https://grafana.com/docs/grafana/latest/alerting/). This lets you set up alert notifications for when metrics reach certain values. Various communication channels are supported.

