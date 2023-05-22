Welcome to the s3 wiki!

s3: as static website hosting
------------------------------
we can host the static websites in s3 since static websites do not require any CPU/memory to run the applications so we can run in s3

we can upload the files in s3 all the files CSS and HTML files

should not create a folder and not upload inside the folder in s3
-------------------------------------------------------------------
I faced this issue 
I created the folder and inside that, I uploaded the all CSS, HTML files
and I enabled public access to the folder, and 
enabled static website hosting in that, 
we are giving "Index document" as index.html and can also give error.html if we get any error while accessing the files we will get an error page displayed

steps to host static website hosting:
---------------------------------------
* 1. upload all the files into s3
* 2. enable acl(this option will be visible when public access is off)
* 3. select all files and "in action, drop-down" make (make public using ACL)
* 4. enable static web site hosting(in that define index.html and error.html(optional))
* 5. will get an endpoint from static website hosting and we can use that endpoint to access the website


here comes one problem:
-----------------------
the endpoint which we got is not https (443) which means not secure 
and if you can make it secure by giving the ACM certificates to that URL
if we have users from worldwide the response might be slow in order to overcome that we can use "cloud front" It make HTTP to HTTPS and whenever you create a distribution in cloud front it copies the entires files to edge locations(150+ edge locations) so that whenever a request comes it will go to the nearest edge location so that leads to quick response compared to the earlier approach

cloud-front --- distribution(s3 bucket)---copies code to edge locations-----endpoint(https port:443)

we can even block-list the countries in the cloud front



S3:(Global Service)
-------------------
But while creating ec2 we need to select the region
we can restrict users at the bucket level by giving bucket-policy
in s3 if we put logs/store data we cannot search, it doesn't do indexing so we cant
Search
cloud watch is also a storage Service it does indexing and allows to search