Here is how to set up and run an aleph instance fed by the memorious crawler for the EU competition portal `eucompetitioncrawler`.

# Aleph

## Setup

Clone aleph:
```shell
git clone git@github.com:alephdata/aleph.git
cd aleph
```

Create your environment file
```shell
# create your environment file from the given template
cp aleph.env.tmpl aleph.env

# generate a secret key for your aleph instance
openssl rand -hex 24
# copy the output
```

Edit `aleph.env` and:
* set the value of `ALEPH_SECRET_KEY` by pasting the secret key you just generated,
* change the value of `ALEPH_UI_URL` to replace `localhost` with the IP address of the server on which Aleph runs.
For more information, see <https://docs.alephdata.org/developers/installation#configuration>.

Allow ElasticSearch to map its memory:
```
sudo sysctl -w vm.max_map_count=262144
```

Build the docker image for aleph:
```shell
docker-compose build
```

Start the docker container:
```shell
docker-compose up -d
```

If you upgrade an existing aleph, don't forget to explicitly perform maintenance:
```shell
docker-compose run --rm shell aleph upgrade
```
Then connect to the docker shell and reindex its content:
```shell
docker-compose run --rm shell
# and in the docker shell
aleph reindex-full
# you can disconnect with Ctrl+D
```

As long as you want aleph to run and its web interface to remain accessible, you can let it run.
If you are on a server, you can log out, it will persist.

The web interface should be accessible at <http://your_ip_address_or_domain_name:8080>.

In order to feed aleph, you will need the "API Secret Access Key" for your account.
On the web interface, click on your user name at the top right and enter the "Settings" menu.
One of the fields contains your API Secret Access Key, copy its value for later use.

If you really want to take aleph down, you need to stop the docker containers:
```shell
docker-compose down --remove-orphans
```

# Memorious


## Setup
Clone :
```shell
git clone git@github.com:SylvainLapoix/search4eu_competition/search4eu_competition.git
cd search4eu_competition/memorious/
```

Edit `Dockerfile` to add a line with the "API Secret Access Key" you found in Aleph earlier:
```shell
    ALEPHCLIENT_API_KEY=<your_api_secret_access_key>
```

## Creating crawlers

## Running crawlers

Build the docker image for the crawler:
```shell
docker-compose build
```
Start the docker container:
```shell
docker-compose up -d
```
Connect to the docker shell:
```shell
docker-compose run --rm shell
```

In the docker shell:
```shell
# list available crawlers
memorious list
# start crawler "competition1_seq"
memorious run competition1_seq
```

Once the crawler is done, you can exit the docker shell (Ctrl+D) and stop the docker containers.
```shell
docker-compose down --remove-orphans
```

## Exploring the data



## Importing documents

## Connecting with Memorious
