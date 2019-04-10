Welcome to the aaf-document-review wiki!
# Overview

From time to time AAF will be upgrading the IdP3 installer. This is a basic guide to identify the steps needs to be taken to mange this process.

## New Release

When a new version of the Shibboleth IdP become available, the AAF will be testing the new version and update the AAF installer. Once it is tested and reviewed it will be added to the AAF Github repository: http://ausaccessfed.github.io/shibboleth-idp-installer/

The current version and all the previous versions are also listed in the Github site: http://ausaccessfed.github.io/shibboleth-idp-installer/about/release.html                                                                           

## Notifications

The AAF will announce the new release via the following channels

 Email notification: via new mailing list: idp-installer@aaf.edu.au
AAF technical newsletter
 

## Upgrading and Maintenance

The upgrading of your IdP should be much simpler now you are using the V3.

AAF suggested reading the release note first. This may have the important information that you need to perform during the upgrade.

 
Once you are ready to upgrade, run the upgrade in test environment first to make sure that it won’t cause any issues before running in the production environment.

To upgrade the current version, run the update script with –u option, which will update the configurations and underlying software packages eg: jetty if required.

update_idp.sh –u


## Testing

Use the AAF attribute validator to test your attributes and verify the attribute values.

Once you are happy with your test IdP, run the upgrade in the production server.



## Questions and Feedback

If you have any questions or feedback please send to AAF Support



