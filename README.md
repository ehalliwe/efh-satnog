creating a dual band uhf / vhf omni ground station for integration with the satnogs network

RTL-SDR V4, nooelec LNA V3, camera mod v3, rpi4 + more to come

www.alicja.space portfolio and www.satnogs.org are very helpful

## instructions

`ssh` into pi, run `sudo satnogs-setup`, update with info as required (https://wiki.satnogs.org/SatNOGS_Setup), then run `sudo docker ps -f 'name=^satnogs_' --format "table {{.Names}}\t{{.Status}}"` and check output, should have a client listed and status with uptime.

use `SoapySDRUtil` framework, and in order to see waterfalls on your local network, install from `sudo apt-get install soapyremote-server`, and make sure it doesn't run on boot `sudo systemctl stop soapyremote-server` and `sudo systemctl disable soapyremote-server`. then start it with `SoapySDRServer --bind="0.0.0.0:55132"` (or similar). to play with the gain, use `SoapySDRUtil --probe` to find details and go through `satnogs-setup` to adjust parameters. 

local ver to run on mac: https://github.com/cjcliffe/CubicSDR-macOSBuild/releases/tag/0.2.8-test6-pluto, will have to allow extra security permissions and the like. 