Welcome to the unifi-docker wiki!


For now this will be a list of frequently asked questions with links to the answers.


# Custom certificates

Custom certificates with unifi get a little complicated. I currently use the method listed as the accepted answer [here](https://community.ubnt.com/t5/UniFi-Wireless/UniFi-Server-HTTPS-Certificate/td-p/338040)
You will need to map `/usr/lib/unifi/data` to a host directory in order to access the keystore using this method.

The official ubiquiti answer to this question is available [here](https://help.ubnt.com/hc/en-us/articles/212500127-UniFi-SSL-certificate-error-upon-opening-controller-page).

This method would require you to use `docker exec` to enter the container.