Welcome to the TPMSTempNet wiki!

Gemini, when I asked about taking TPMSTempNet in the direction of being able to dispatch firefighters to the area of "vehicle on fire" (no good):

> However, this exact SDR/TPMS topology is highly viable for a different public safety application: Urban Heat Island mapping.
Because asphalt absorbs and retains solar radiation, tracking the slow, ambient temperature rise of hundreds of parked tires across a city could give meteorologists incredibly granular, block-by-block data on heatwave intensity at the street level—something traditional weather stations cannot measure.

# Note on garaged/indoor-stored vehicles

The logic only avoids TPMS temperature readings at the extremes, so if you find your garaged/indoor-stored vehicle's temperature to be too mildly-inconsistent to neighbors' actual weather stations (when you read the [TPMS INTERCEPT] terminal prints, not running as a daemon), you may opt to minus its -R <###> entry from the weewx.conf `cmd =` line, eg. `-R -<###>` (versus removing it entirely; it's easier to remove the - than to figure out what to replace). Only do this if your vehicle is the only one parking nearby of that kind. ([number:device legend here](https://github.com/merbanan/rtl_433#running))

# Security system?

If you... 
* run in terminal instead of the daemon 
* enable terminal bell/sound? `/path/to/weewxd /path/to/weewx.conf | awk '{print $0; printf "\a"}'`
* exclude your own vehicle's TPMS model # (see above)

... you can get alerted when anyone else's vehicle with supported TPMS comes within range & gets intercepted. 

If your own vehicle's temperature is consistent to neighbors' actual weather stations, with your TPMS model # **not** excluded in `weewx.conf`, just append `| grep --line-buffered -Ev "TPMSserial1|TPMSserial2|TPMSserial3|TPMSserial4"` (or however few actually work) before `| awk '{print $0; printf "\a"}'`