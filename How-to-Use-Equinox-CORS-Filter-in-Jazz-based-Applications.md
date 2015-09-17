###1. Run _mvn p2:site_ in **equinox-cors-filter.p2.repo**.
###2. Run _mvn install_ in **equinox-cors-filter**.
###3. Run _mvn install_ in **equinox.cors.filter.feature**.
###4. Run _mvn install_ in **equinox-cors-filter.update-site**.

![Alt text](../wiki/images/installUpdateSite-1.png?raw=true)

###5. Copy the update-site to some Jazz Application (ex.: /server/conf/ccm/sites/equinox-cors-filter-update-site).

![Alt text](../wiki/images/installUpdateSite-2.png?raw=true)

###6. Create a provision profile file that represents the update-site (ex.: /server/conf/ccm/provision_profiles/cors-update-site.ini).

![Alt text](../wiki/images/installUpdateSite-3.png?raw=true)

###7. The file must be in the _provision_profiles_ dir of the Jazz Application and must have the following content:

url=file:dir_to_the_update_site (ex.: ccm/sites/equinox-cors-filter-update-site)  
featureid=equinox.cors.filter.feature 