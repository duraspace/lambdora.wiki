
As of: 2017-11-07 20:10:00 UTC 

After a final round of troubleshooting, the following details were captured:

At this point the Hyku application has been pointed to Lambdora as a Fedora alternative. The default Admin Set can be created using the rake task which exists for this purpose in Hyku. That Admin Set will show up in the UI and is functional. However, creating an Admin Set which is not the default, through the UI, fails. This appears to be a failure not during creation, but during display.

1. The AdminSet creation process from the UI seems to result in equivalent triples.  Those triples get stored properly in DynamoDB, and are accessible via GET, e.g. https://627cys77vl.execute-api.us-east-1.amazonaws.com/dev/dev/abab7f63-5a3e-44f0-8a65-01133ecc7057
1. I see no significant difference in triples from that UI created AdminSet and the "default" (created by the rake command): https://627cys77vl.execute-api.us-east-1.amazonaws.com/dev/dev/ad/mi/n_/se/admin_set/default
1. The AdminSet created from the UI is *not* fully indexed in Solr. Compared to the Default AdminSet, the title seems to be missing. Not sure why that is.
1. However, Hyku seems to "know" the AdminSet exists, as I can use its identifier to try and load it: http://ec2-34-230-187-85.compute-1.amazonaws.com:3000/admin/admin_sets/abab7f63-5a3e-44f0-8a65-01133ecc7057/   It does NOT throw a 404 (as an invalid ID would). However, this results in the `Model mismatch. Expected AdminSet. Got: ActiveFedora::Base` error 
1. Looking at the code in Hyku / ActiveFedora, that "Model mismatch" error (in #3) seems to ONLY be thrown when the `hasModel` predicate is not found. See https://github.com/samvera/active_fedora/blob/11-4-stable/lib/active_fedora/relation/finder_methods.rb#L210.  But, that predicate is clearly listed in the GET request (see #1).
1. Maybe we should check the backend logs to see what URL Hyku attempts to access for this AdminSet?  Maybe it's invalid in some way?
So, maybe this page: http://ec2-34-230-187-85.compute-1.amazonaws.com:3000/admin/admin_sets/abab7f63-5a3e-44f0-8a65-01133ecc7057/  is not making a complete valid GET request (and possibly returning zero triples back? or not including the necessary "hasModel" triple?)

In summary, I'm not 100% certain the issue is in AdminSet *creation* (though #2 is a bit odd).  The error itself is thrown from the "show" page (i.e. http://ec2-34-230-187-85.compute-1.amazonaws.com:3000/admin/admin_sets/abab7f63-5a3e-44f0-8a65-01133ecc7057/) which is redirected to *after* AdminSet creation.  This "show" page URL is quite different from the Default AdminSet "show" page (http://ec2-34-230-187-85.compute-1.amazonaws.com:3000/admin/admin_sets/admin_set%2Fdefault?locale=en).  So, it's possible the GET request it creates is different somehow

Finally, in case it helps, I added notes here on how to completely "reset" the data (without redeploying). It requires clearing data from DynamoDB, Solr and Postgres. https://github.com/duraspace/lambdora/wiki/Hyku-Test-Environment-Hints#clearing-out-data