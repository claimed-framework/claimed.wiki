# Why is the setup of the learning environment so complicated?

Using a complex cloud environment is complicated. Initially, we thought that learners this way get a real feeling how Data Science projects in the Cloud look like. But we've received quite a few complaints, therefore we are currently working on facilitating the setup and preparing all necessary data sets upfront. For the "Fundamentals of Scalable Data Science" we have a prototype notebook available which points to the new data source. It accesses a PARQUET file in IBM Cloud Object Store and it runs in Spark 2.1 (python 2.7 and python 3.5) as well as Spark 2.3 (python 3.x)

https://github.com/IBM/coursera/blob/master/coursera_ds/assignment2.1_spark2.3_python3.5_cos.ipynb

# Why haven't you migrated to Spark 2.3 yet?

We've actually started, the first assignment is already ported:
https://github.com/IBM/coursera/blob/master/coursera_ds/assignment2.1_spark2.3_python3.5.ipynb

Our main issue is that the Spark 2.3 environment consumes 1.5 capacity unit hours which you only have 50 free per month. We are currently working with IBM to fix this for the coursera courses


# Submission Errors lessons learned from the "Scalable Data Science" course

Thanks a ton Harry Goldman for your post
https://www.coursera.org/learn/ds/discussions/all/threads/IVbnjBBnEemnswrJNEsCnA?sort=createdAtDesc

* Don't cast to float. I read this somewhere and it didn't register at first. I had in my SQL code: float(1/COUNT(***)) get rid of it. make it: 1/COUNT(***)
* There has been a lot of back and forth about the #AXX code. If you don't have a good ASCII editor, get one. I use Notepad++, have for years. After you download the .py file, open in your editor and make sure the code is: #axx (left justified, starting in column 1.) EVERY other combination I tried failed and triggered various unhelpful errors.
* If you are using the SQL version of the code for the Kurtosis and Correlation functions, watch your indents. In the original notebook some of this code is indented and some is not. Highlight all lines of your function, press [SHIFT][TAB] as many times as you need to to move everything to the left (column 1) then [TAB] once to indent properly. Here again, bad indents on this code cause errors with no basis in reality.
* In the Correlation function you may find you are returning an object instead of a value, or you may be returning the wrong kind of value. I wrapped the entire SQL calculation in a ROUND function to 4 decimals and this solved the problem. So it looks like: return round(spark.sql(""" .... ,4)

# How do I share a GIST of my notebook

In IBM Watson Studio (dataplatform.ibm.com) open the notebook causing trouble, then click on File->Download as->Notebook (.ipynb). Then open this file in a text editor. Open https://gist.github.com/ and past the contents into the text area. Finally assign a name ending with .ipynb and click on "create secret gist". Then share the link to the GIST in the forum

# No Data in DataBase (washing), by Andreas Schindler
https://www.coursera.org/learn/ds/discussions/all/threads/NO4eN-rpEeiiEwoT1x1_IA

It seems that for some reason the data limit function prevents getting data to the washing database table. So I hooked up the flatten schema node directly to the database (see screenshot).

Note: To get this work you additionally have to tell your cloudant node that you allow saving other data than msg.payloads by unchecking the checkbox as shown below.

On top of that be aware that this setting will just keep on spamming your database with an unlimited amount of data. So better disconnect your database after having finished the assignment ... :-)

![](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/7J1_2f7EEeiixgqCUDoEfA_fb136984a047bf5c2d95d403b03679e2_workaround.jpg?expiry=1545436800000&hmac=MpZyiX7ugVBWgjKUKGmRsIz3ic86kPAkaPiSDEvA2NQ)

# Account activation email ends up in spam filter
I am trying to create an account on the IBM Cloud and when it sends out an email to confirm the account I don't get it. I assume my spam filter is filtering out. For those of you who have not deleted the confirmation email could you tell me the address it came from so I can enter that into the allowed list on the filter.

=> no-reply@cloud.ibm.com

# Grader error_malformed feedback 
This error from the grader means that something is totally screwed up and teaching stuff needs to look into this. This often happens of you have print / show statements in the notebook which confuses the grader. We are trying to channel all print statements to /dev/null but sometimes it doesn't work. The grader creates a JSON output but if it is interleaved with print statements coursera gets confused. Also sometimes the templates gets screwed up. The grader searches for a string "axx" but if it is commented out the wrong way it gets confused, please stick to the original template or re-import and migrate your code to the untouched template.

# Not able to see "Launch" Button in Cloudant Database
The UI of IBM Cloud constantly *improves*. So please click on the blue link top/middle of the service details page

# 'credentials_1' is not defined
Please rename credentials_2 to credentials_1

# Is it possible to change the Country/Region, in a already existing account?
it's complicated in a free tier, it's possible through support but takes long

faster solution, create a new IBM account using another email id

# reached monthly quota on Watson IoT Platform / MQTT broker reached

After 200MB you need to wait for 1 month or create a new cloud account using a different email id

#Service broker error: you can only have one instance of a lite plan per service

if this is in watson studio there is always a new/existing tab and on the existing one just choose an existing instance...

# I'm tired of creating new email ID's for creating secondary cloud accounts

Use a free drop email provider like spamgourmet.com

# The peer review takes a long time, my subscription is about the expire

On a regularly basis (e.g. every week or so) I'm assessing the last submissions which didn't get 3 reviews within the last 2 weeks. In case this takes to long for you (e.g. subscription expires) please ping us in the forum. Worst case please file a ticket with coursera afterwards and let us know the ticket number so we can support the case with coursera

# Usage Limit Reached (of Watson Studio Runtime)

Currently there are only two free runtime environments available. The external Spark 2.1 service and the non-spark 1 CPU/4 GB RAM runtime without Spark. The latter is ok for the AI course except week 4. For all other courses please stick with the Spark v2.1 runtimes because if you use the 1 CPU/4 GB RAM runtime with Spark 2.3 you will also exceed your free monthly capacity unit hours very fast. Using Spark 2.1 is explained in the https://github.com/IBM/coursera/wiki/Environment-Setup page:

Setup Watson Studio with Spark 2.1 (not 2.3!)

https://www.youtube.com/watch?v=SOFSNWj4kZE

# washing table looks different
![](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/FXCFFvWjEeiaxBKyA9PBAg_7f90d296a11221cf1aa91345345672be_Screenshot_9.png?expiry=1545609600000&hmac=chc9zrMH4kQDOBHzG__tNmhkH_ylwpR0OL8dA-IcfkA)

This means you have bypassed the "flatten schema" node in NodeRED ... just delete the database and start over again having the node connected correctly... 

# if there is anomaly in the data the reconstruction error will show that in that place something is wrong. But if the neural network sees it once and next time that shape/point appears, it will be treated as normal data. How can this thing can be overcome ?

the way to do it is using semi-supervised learning

1st, you need to add continuous check-pointing of your weights

then on an alert a domain expert needs to verify if it was a true alert, if yes, rollback training to the weights on the checkpoint before the alert was triggered, otherwise just continue, next time likelihood of a false positive is less

note: this system works only for stationary data

# Can't get the IoT Phone App working

We are going to remove the test data generation part from the course soon, so please just use the following credentials in all jupyter notebooks to access my dataset for now

sorry for the inconvenience....updating the course is work in progress, will be finished in 2-3 weeks...
Just use my credentials for now, this is an already pre-populated database
> credentials_1 = {
>   'password':"""4b5403df0d792637f53845b5b93c089d8fc7f225ba85306f0deeaa4518df1804""",
>   'custom_url':'https://ab28a05d-e0f8-43a2-9930-cfa9e2737b8f-bluemix:4b5403df0d792637f53845b5b93c089d8fc7f225ba85306f0deeaa4518df1804@ab28a05d-e0f8-43a2-9930-cfa9e2737b8f-bluemix.cloudant.com',
>   'username':'ab28a05d-e0f8-43a2-9930-cfa9e2737b8f-bluemix'
> }

# I've accidentally deleted the demo flow or the demo flow was not populated to NodeRED for Assignment 1
Just use the following flow to submit: https://gist.github.com/romeokienzler/c180a3436728d67f14ba5e5274ac468b

# "JavaPackage object is not callable" when using Apache SystemML
Please make sure you are using a python 2.7 notebook under Spark 2.1 (for now, we still need to migrate to Python 3.X and Spark 2.3). Please see https://github.com/IBM/coursera/wiki/Environment-Setup on how to add a Spark 2.1 service to your project

# syntax error

`result_array_ts = result_rdd.map(lambda (ts,voltage): ts).collect()`
SyntaxError: invalid syntax 

Please use either python 2.7 or change the syntax to:

`result_array_ts = result_rdd.map(lambda ts_voltage: ts_voltage[0]).collect()`

`result_array_voltage = result_rdd.map(lambda ts_voltage: ts_voltage[1]).collect()`

# /bin/sh: 1: zip: not found
You need to run in a Spark 2.1 notebook, not 2.3, please check the setup video for 2.1 https://github.com/IBM/coursera/wiki/Environment-Setup

# How can I change the region from UK/London to US South/Dallas?
It is not officially supported in a free account but Jean-Thierry BONTINCK found out the following solution:

_But I've found a way to solve that. First I've deleted all the resources created so far. Then I went into Account, Organization Cloud Foundry, click in the only item, then add a new space located in US South and delete the old one (that was in UK). It needs some time to refresh (a couple of hours) and after that, I was able to re-create a new Watson Studio Lite, then a new project and add some Spark resource without issue._

#I am just starting it today. But it says I have to submit the first week assignment in 1 min. When does then next schedule start?

You can join and switch sessions and taking you credit over the sessions so no need to worry

# I have imported spark as a service into my project but I am still getting the Sparksession is not defined error. Any help is appreciated. 

you need to select the spark service runtime when creating or importing a notebook

# washing database not found

two possibilities

1) you've connected the "limit to max 5000 entries" and the "washing" node too late after deployment, therefore no more date is sent after the "limit to max 5000 entries" node => just restart the application in the IBM Cloud dashboard, this will reset the counter

2) you have a rarely but known issue in the configuration => double click on the "washing" node and change the database name to washing2, then close and click on deploy. After that change it back to washing and again, click on deploy (make sure you haven't exceeded your 5000 entries in the meanwhile, otherwise just restart the application

We'll remove data creating steps from all the courses in the near future, so sorry for the inconvenience, in the near future you only need to work within Watson Studio only...


