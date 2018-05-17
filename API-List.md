**Flowz-Dir-Listing**

https://api.flowzdigital.com/serverapi/flows-dir-listing

POST
{"foldername":"/var/www/html/websites/5a9fb7fb4135780015eb13d8/0a0e9bb692fe42e9b78eba235e43ac16/public/assets","type":"folder"}

{"filename":"/var/www/html/websites/5a9fb7fb4135780015eb13d8/0a0e9bb692fe42e9b78eba235e43ac16/public/index.html","type":"file"}




**Project Configurations**

https://api.flowzdigital.com/serverapi/project-configuration

POST
{"id":"0a0e9bb692fe42e9b78eba235e43ac16","userEmail":"webmaster1@gmail.com","websiteName":"newecom","userId":"5a9fb7fb4135780015eb13d8","subscriptionId":"634cad90-18b5-4e0b-ac5b-afe9f9e784f9"}

GET
https://api.flowzdigital.com/serverapi/project-configuration

**gitlab-add-repo**

GET
https://api.flowzdigital.com/serverapi/gitlab-add-repo/:repoId

GET
https://api.flowzdigital.com/serverapi/gitlab-add-repo?nameOfRepo=reponame&userDetailId=5a9fb7fb4135780015eb13d8


**clone-website**

GET
https://api.flowzdigital.com/serverapi/clone-website?sourceProjectName=0a0e9bb692fe42e9b78eba235e43ac16&userDetailId=5a9fb7fb4135780015eb13d8&destinationFolderName=041f75aad15048809fc95f28a442cc54


**commit-service**

GET
https://api.flowzdigital.com/serverapi/commit-service?projectId=2125&privateToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1YTlmYjdmYjQxMzU3ODAwMTVlYjEzZDgiLCJpYXQiOjE1MjY1NTI4ODksImV4cCI6MTUyNjYzOTMxOSwiYXVkIjoiaHR0cHM6Ly95b3VyZG9tYWluLmNvbSIsImlzcyI6ImZlYXRoZXJzIiwic3ViIjoiYW5vbnltb3VzIn0.r58pd7NUcVkp5v93_yE9l1T2j3-xrkRb1ELyMGwNoTE

GET
https://api.flowzdigital.com/serverapi/flows-dir-listing?website=5a9fb7fb4135780015eb13d8&subscriptionId=634cad90-18b5-4e0b-ac5b-afe9f9e784f9