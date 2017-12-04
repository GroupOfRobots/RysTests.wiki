1. Clone/checkout the repo: `git clone https://github.com/GroupOfRobots/RysTests.git`
2. Enter the directory: `cd RysTests`
3. Compile: `make`
4. Until `Averages` (printed when program ends) are close enough to `0 0 2048 0 0 0`:
    * Run calibration program with previously calculated offsets as params (start with 0s): `bin/calibration 0 0 0 0 0 0`
    * Wait at least 10s for the sensor to stabilize
    * Press enter to start gathering measurements and press enter again to end it and calculate averages
    * Copy values printed under `avg+offest` - these are the new offsets
    * Goto 4.
