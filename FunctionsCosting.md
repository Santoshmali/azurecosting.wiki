# Why should i use Azure Functions?

* Its Server less, I don't need to manage anything related hosting.
* No major events fire before my code get executed, so its fast to execute.
* I can trigger my function on different types of events occurred, like New records in db, some messages in service bus, new file in storage etc.
* I can configure when azure function infrastructure should scale up
* It provide default authentication for me, i dont need to manage it separately.

# In Which scenario i should use it?

* If i want to send notification on specific scheduled time, i can send it. For example daily basis i wanted to send push notification for mobile app.
* I want IoT data processing, like at end of day i want to summarize the temperature data and provide results, how overall temperature was

# How much it costs to me?
https://azure.microsoft.com/en-us/pricing/details/functions/

There different plans 
* **Consumption plan** : Azure provides all of the necessary computational resources. You don't have to worry about resource management, and only pay for the time that your code runs.

* **Premium plan** : You specify a number of pre-warmed instances that are always online and ready to immediately respond. When your function runs, Azure provides any additional computational resources that are needed. You pay for the pre-warmed instances running continuously and any additional instances you use as Azure scales your app in and out.

* **App Service plan** : Run your functions just like your web apps. If you use App Service for your other applications, **your functions can run on the same plan at no additional cost** .

I will need **storage account** to store my code while running, so it costs 
First 50 TB per month - (14.38 rs per GB for Premium plan), (1.4 rs per GB for HOT tier), (0.79 rs per GB for Cool tier), (0.15 rs per GB for archive tier), So mostly i will be using HOT tier. So it should costs 1.2 rs per GB ONLY FOR Storage account.

Operations and Data transfer 

