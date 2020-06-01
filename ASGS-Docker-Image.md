Notes:
* This is for _2019stable_, which is not the latest being used for the 2020 Hurricane Season.
* ADCIRC is not installed by default and must be obtained elsewhere

1. user installs Docker for their host (e.g., their laptop) - https://www.docker.com/get-started
2. via commandline or terminal once Docker is installed,
  
> docker run -it asgsdockerhub/2019stable

3. (user observe you are in the ASGS Shell)
4. run "verify" to see Perl and Python env validated,

> asgs (default)> verify

Docker image site:
https://hub.docker.com/r/asgsdockerhub/2019stable