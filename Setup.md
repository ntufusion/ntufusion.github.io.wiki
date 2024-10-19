# Setup steps
1. Clone repository to local machine.
2. Install necessary backends/GUIs, if needed.
3. Configure settings for serving website locally (for testing).

## Clone repository to local machine

## Backends/GUIs
### Windows
### Mac
### Linux
Follow https://jekyllrb.com/docs/installation/ubuntu/ .

## Configure local serve
### Windows
### Mac
### Linux
1. Duplicate `_config.yml` and call it `_config_dev.yml` : `cp _config.yml _config_dev.yml`
2. Edit `_config_dev.yml` : change base URL to `http://localhost:4000/`
3. Serve: `bundler exec jekyll serve --config _config.yml,_config_dev.yml`
    * **DON'T** follow readme!
4. Kill serve: `CTRL + C`