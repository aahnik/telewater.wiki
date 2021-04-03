To get a better understanding of `telewater`, it is recommended that you read all other wiki pages before reading this one.

Follow the given steps to deploy `telewater` easily to [Digital Ocean](https://digitalocean.com/) cloud platform.

## Create a new App

![create-app](https://user-images.githubusercontent.com/66209958/113475188-aab3a200-9491-11eb-8649-9c4111d05a1b.png)

Click **Create** -> *Apps*

### Step 1 

![source-is-docker-hub](https://user-images.githubusercontent.com/66209958/113475207-c1f28f80-9491-11eb-84d1-5b90e6a4ee3c.png)

Choose **Docker Hub** as the source.

### Step 2

![set-repo-path](https://user-images.githubusercontent.com/66209958/113475219-d171d880-9491-11eb-8729-95cce9663bf7.png)

The **repository** path is _"aahnik/telewater"_. Leave the **tag** _empty_ to use the latest version.

### Step 3

Choose the **type** as _"Worker"_ (as we are not making any web app).

![type-worker](https://user-images.githubusercontent.com/66209958/113475243-fbc39600-9491-11eb-9c2e-96fb0487d43d.png)

You can now set the values of the [environment variables](https://github.com/aahnik/telewater/wiki/Environment-Variables) from this beautiful interface provided by Digital Ocean.

![env-vars](https://user-images.githubusercontent.com/66209958/113475299-64ab0e00-9492-11eb-818a-3dc7b8bd2c63.png)

### Step 4

Give any name to your app.

![name-your-app](https://user-images.githubusercontent.com/66209958/113475309-7ab8ce80-9492-11eb-847d-e0848f726596.png)

After this, you will be lead to a pricing page. Choose a pricing plan suitable for you and click "Launch basic app".

If you are confused about pricing, then in my experience the minimum price of 5$ provides full heavy-duty performance. Go ahead with the minimum price plan.


## See the magic happen

Take a deep breath. Your dreams are now going to come true.

![deploying](https://user-images.githubusercontent.com/66209958/113475342-a6d44f80-9492-11eb-969f-dd0707116bc5.png)

![deploy-succeded](https://user-images.githubusercontent.com/66209958/113475346-adfb5d80-9492-11eb-96f2-fba71b423c9e.png)

![app-health-good](https://user-images.githubusercontent.com/66209958/113475352-b5226b80-9492-11eb-83a3-b777b07f6cee.png)


## Stop the app

For any reason, if you want to stop the app (Digital Ocean will not bill you anymore) then you can destroy it. Under the settings tab, scroll to the bottom and click "Destroy"

![image](https://user-images.githubusercontent.com/66209958/113475385-f286f900-9492-11eb-8a36-f9d237ff6de5.png)

And yeah! Thats the end of the story.
