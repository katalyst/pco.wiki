## Deploying

**Production:**  
``grunt deploy``   

**Staging:**  
``rsync -rv dist/* client@client.katalyst.com.au:/home/client/public_html/ppcons``  