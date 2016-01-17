# Download v0.5.10
[Raspberry Pi Binary package](http://download1473.mediafire.com/93www7cpe6gg/gx50xalmq6j22du/0.5.10.tar.gz)

## [Live demo](http://raspchat.sibte.so/)

## Running instructions
You can download by simply running:
```
wget http://download1322.mediafire.com/cm9bc9f8jtrg/ax337ealxerx8eu/raspchat.0.5.tar.gz
```
Once downloaded
```
tar vxzf raspchat.0.5.tar.gz
cd dist
nohup ./arm-server -mode prod -bind :9090 -log /path/to/logfile.log -dbPath /path/to/db > /dev/null &
```
Navigate to http://pi-host:9090/, enjoy!

# Older versions
## Download v0.5 
[Raspberry Pi Binary package](http://www.mediafire.com/download/ax337ealxerx8eu/raspchat.0.5.tar.gz)
