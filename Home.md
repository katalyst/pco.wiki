See https://trello.com/c/9ciGlha9/50-ppcons-updates for details regarding Ember build and updating issues previously attempted    


## Deploying

**Production:**  
This project is maintained as a github pages app. Just push to branch: `gh-pages` to deploy to production.   

**Staging:**  
``rsync -rv dist/* client@client.katalyst.com.au:/home/client/public_html/ppcons``  