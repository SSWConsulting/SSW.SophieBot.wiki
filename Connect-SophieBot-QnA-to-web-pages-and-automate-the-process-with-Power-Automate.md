# How to intergrate SophieBot to existing WebPage

SophieBot is able to transfer your web page into question and answer(QnA), so people do not need to go to multiple page for answers. Note this is just for concept illustration rather than production.

**Don't manually sync web page to SophieBot!**

## Simple Intergration

Some of the web pages are very AI-friendly, which means you can easily intergrate your page to SophieBot by simply providing an URL, in this instruction, we will take [SSW email rules](https://www.ssw.com.au/rules/rules-to-better-email) as an example.

1. Go to SophieBot QnA maker

Find the product champion of SophieBot and ask for access to QnA maker.

2. Set up QnA maker for the web page you want to intergrate

After you have access to QnA maker you can now add a web page to SophieBot. First Clike the setting button inside the green area.

![image](https://user-images.githubusercontent.com/48227836/174930660-abdfd279-3c6e-4cf9-a250-c061fc9dbc53.png)
**Figure: Navigate to setting page**

Then click the Add Url button first and put in SSW Email rules URL: https://www.ssw.com.au/rules/rules-to-better-email. After giving the SSW email rule URL, we can click the 'Save and train' button on the top to sync the website into SophieBot QnA

![image](https://user-images.githubusercontent.com/48227836/174932077-139b4c6f-7ff1-4250-9729-7099a86ecf45.png)
**Figure: Sync SSW email rule into SophieBot**

3. Test SophieBot QnA with your questions!

## Complex intergration
In order to boost user experience, some of the web pages from progressive web appilcation is not easy to be parsed by the SophieBot QnA maker. In this scenario, we need to transfer the web page to a machine readable page or a CSV. In this tutorial we will transfer the SSW intranet to a machine readable page using Power Automate flow.

1. Create Power Automate and set up a HTTP trigger

A HTTP trigger in Power Automate flow is similar to a HTTP endpoint, in this case, we are using the HTTP trigger to serve an page that can transfer from sharepint page to a simple machine-readable page.

Go to [Power Automate](https://australia.flow.microsoft.com/manage/environments/Default-ac2f7c34-b935-48e9-abdc-11e5d4fcb2b0/flows) and click the button 'My flows' to navigate the Power Automate Flow portal.

Click the 'New Flow' button on the top and then click the 'Instant cloud flow button' on the pop up to create a Power Automate Flow instance.

![image](https://user-images.githubusercontent.com/48227836/174949914-6a659e3b-9de9-4473-bf14-84e1fa52db15.png)
***Figure: Create new Power Automate flow-1***

In the 'Build an instant cloud flow' pop up window, find the trigger 'When an HTTP request is recueved' and then click create.
 
![image](https://user-images.githubusercontent.com/48227836/174951667-e0b853f1-32f4-4cba-a114-bf365b65d986.png)

***Figure: Create new Power Automate flow-2***

2. Set up the flow

After the trigger is setup and the flow is created, you will be redirected to a new page where you can set up your page. Click the '+New step' button. Search 'send' in the search box and click 'Send an HTTP reuqest to SharePoint'.

![image](https://user-images.githubusercontent.com/48227836/174954914-dc4ded02-3cfb-4f29-8bc3-8711225333b3.png)

***Figure: Create a send HTTP request Operation - 1***

The field 'Site Address' is your target SharePoint page while the field 'Uri' is actually the query(I know it is confusing!) Fill in the 2 fileds according to your need, you can refer to [SharePoint API dcumentation](https://docs.microsoft.com/en-us/sharepoint/dev/sp-add-ins/get-to-know-the-sharepoint-rest-service?tabs=http#bk_learnmore) if needed.

![image](https://user-images.githubusercontent.com/48227836/174958608-e1d0b5b4-5877-4c78-b63e-a40b8abb15e9.png)

***Figure: Create a send HTTP request Operation - 2***

Now we have the SharePoint content, the next step is to parse the content into Object. In SharePoint we use Parse Json action to transfer JSON response to Object. For more information, please read [How to use Parse JSON action in Power Automate](https://techcommunity.microsoft.com/t5/microsoft-365-pnp-blog/how-to-use-parse-json-action-in-power-automate/ba-p/2121861). To add a Parse Json action, click the button '+ New step', then click 'Built-in' and choose 'Data Operation'.
![image](https://user-images.githubusercontent.com/48227836/175221003-e3ed3824-b702-414d-b67b-87d22e59387a.png)
  ***Figure: Create a Json Parse operation***

CLick Parse JSON in the Actions type, the you are able to create your Parse Json Operation. Click the Content Box and choose the data Body you just recieve from HTTP request and define a shcema for that request.

![image](https://user-images.githubusercontent.com/48227836/175221704-d70d3eb8-5291-4270-8e98-f3e415fa32d5.png)
  ***Figure: Configure a Json Parse operation***

Lastly, we can serve the transfered page by send back a HTTP response. Set the satus code to 200 and the Content-Type as 'text/html; charset=utf-8', then in the 'body' form, choose the 'CanvasContent1' which was just parsed from the 'Parse JSON' operation. Click Save to save the flow you just created

![image](https://user-images.githubusercontent.com/48227836/175222559-618293c4-159c-4c68-a095-d563b838eaec.png)
  ***Figure: Configure a response***

3. Test the flow

Now it is time to test the flow, if you click the trigger 'When a HTTP request is received', you should now be able to see URL copy and paste the URL to you browser, you will be able to see the generated web page. Now, use this URL in the [simple intergration](#simple-intergration), and you should be able to generate an QnA with this page.

![image](https://user-images.githubusercontent.com/48227836/175223316-2afdc38f-8178-4f1d-821f-26597bc77aa1.png)
 *** Figure: The generated web page***


# Automatically update the QnA when changing the content in Share Point.

We know how to sync webpage to QnA maker now, but what should we do if the content in Share Point has chaged? Apparantly, it is not a good idea to update the QnA manually every time the Share Point changes. In order to automate the process, we need to create a Power Automate Flow.

1. Define the intergration type 

Check if your page is machine readable.If it is readable, use the page URL, otherwise use the [complex intergration](#complex-intergration) to generate a machine readable page, and use the generated URL.

2. Create a Power Automate flow 

In the Power Automate portal, click '+ Create' -> 'Automated cloud flow' -> chosse 'When a file is created or modified (properties only)' and then click 'create' to create the flow.

![image](https://user-images.githubusercontent.com/48227836/175226887-dfd9677b-9ede-453d-8dc3-a9c0fcad7864.png)
  ***Figure: Create a flow that is triggered by Power Point change***

In the trigger, fill in the Site address, Library Name and the Folder name according to the page you want to listen to.

![image](https://user-images.githubusercontent.com/48227836/175227552-4f81e805-5a0f-499c-9043-aea9a0fcabce.png)
  ***Figure: Set up address and name***

3. Configure the condition

Add a Condition Operation and set the 'Version numbers' to end with .0, make a switch Operation to only sync to QnA on certain content change, in our case it is "​Where do you want to go today?".

![image](https://user-images.githubusercontent.com/48227836/175229517-30036ccf-8864-4196-bf11-d782189db965.png)
  *** Figure the bif picture of condition operations***

Then we need to make a sequence HTTP call to update the QnA, you can simply dulicate what this [flow](https://australia.flow.microsoft.com/manage/environments/Default-ac2f7c34-b935-48e9-abdc-11e5d4fcb2b0/flows/shared/b1ab706a-59e1-46e9-962f-1378464c828f) has done. However in the section Refresh QnA, you need to replace the URL with the URL you get in the step one.

![image](https://user-images.githubusercontent.com/48227836/175231145-21fe0c71-9023-490f-b07e-ee2dde66fdb0.png)

 ***Figure: Replace URL***

***Note: if you don't have access to the flow, contact to the scrum master of SophieBot team***

Now you can automatically sync Share Point to SophieBot!!!

