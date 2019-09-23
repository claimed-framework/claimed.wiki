# Why is the setup of the learning environment so complicated?

Using a complex cloud environment is complicated. Initially, we thought that learners this way get a real feeling how Data Science projects in the Cloud look like. But we've received quite a few complaints, therefore we have removed all requirements for generating data and provide all notebooks to point to a data source with pre-poulated data

# Shall I use Spark 2.1 or 2.3?

We've actually finished migrating all notebooks to Spark 2.3, so please use Spark 2.3

Our main issue is that the Spark 2.3 environment consumes 1.5 capacity unit hours which you only have 50 free per month. We are currently working with IBM to fix this for the coursera courses

Please refer to this video for getting a detailed explanation on environment setup where we explain how to bring down the consumption to 1 capacity unit hour.
https://github.com/IBM/coursera/wiki/Environment-Setup


# Submission Errors lessons learned from the "Scalable Data Science" course

Thanks a ton Harry Goldman for your post
https://www.coursera.org/learn/ds/discussions/all/threads/IVbnjBBnEemnswrJNEsCnA?sort=createdAtDesc

* Don't cast to float. I read this somewhere and it didn't register at first. I had in my SQL code: float(1/COUNT(***)) get rid of it. make it: 1/COUNT(***)
* There has been a lot of back and forth about the #AXX code. If you don't have a good ASCII editor, get one. I use Notepad++, have for years. After you download the .py file, open in your editor and make sure the code is: #axx (left justified, starting in column 1.) EVERY other combination I tried failed and triggered various unhelpful errors.
* If you are using the SQL version of the code for the Kurtosis and Correlation functions, watch your indents. In the original notebook some of this code is indented and some is not. Highlight all lines of your function, press [SHIFT][TAB] as many times as you need to to move everything to the left (column 1) then [TAB] once to indent properly. Here again, bad indents on this code cause errors with no basis in reality.
* In the Correlation function you may find you are returning an object instead of a value, or you may be returning the wrong kind of value. I wrapped the entire SQL calculation in a ROUND function to 4 decimals and this solved the problem. So it looks like: return round(spark.sql(""" .... ,4)

# How do I share a GIST of my notebook

In IBM Watson Studio (dataplatform.ibm.com) open the notebook causing trouble, then click on File->Download as->Notebook (.ipynb). Then open this file in a text editor. Open https://gist.github.com/ and past the contents into the text area. Finally assign a name ending with .ipynb and click on "create secret gist". Then share the link to the GIST in the forum


# Account activation email ends up in spam filter
I am trying to create an account on the IBM Cloud and when it sends out an email to confirm the account I don't get it. I assume my spam filter is filtering out. For those of you who have not deleted the confirmation email could you tell me the address it came from so I can enter that into the allowed list on the filter.

=> no-reply@cloud.ibm.com

# Grader error_malformed feedback 
Please first make sure that you've actually submitted a python file and not a jupyter notebook (only applied to the Fundamentals of Scalable Data Science course). Otherwise, this error from the grader means that something is totally screwed up and teaching stuff needs to look into this. This often happens of you have print / show statements in the notebook which confuses the grader. We are trying to channel all print statements to /dev/null but sometimes it doesn't work. The grader creates a JSON output but if it is interleaved with print statements coursera gets confused. Also sometimes the templates gets screwed up. The grader searches for a string "axx" but if it is commented out the wrong way it gets confused, please stick to the original template or re-import and migrate your code to the untouched template.


# Is it possible to change the Country/Region, in a already existing account?
it's complicated in a free tier, it's possible through support but takes long

faster solution, create a new IBM account using another email id



# I'm tired of creating new email ID's for creating secondary cloud accounts

Use a free drop email provider like spamgourmet.com

# The peer review takes a long time, my subscription is about the expire

On a regularly basis (e.g. every week or so) I'm assessing the last submissions which didn't get 3 reviews within the last 2 weeks. In case this takes to long for you (e.g. subscription expires) please ping us in the forum. Worst case please file a ticket with coursera afterwards and let us know the ticket number so we can support the case with coursera

# Usage Limit Reached (of Watson Studio Runtime)

Currently there is only one free runtime environments available. The non-spark 1 CPU/4 GB RAM runtime without Spark. The latter is ok for the AI course except week 4. For all other courses please stick with Spark 2.3 and reconfigure the environment to use only one worker as explained here https://github.com/IBM/coursera/wiki/Environment-Setup page


# if there is anomaly in the data the reconstruction error will show that in that place something is wrong. But if the neural network sees it once and next time that shape/point appears, it will be treated as normal data. How can this thing can be overcome ?

the way to do it is using semi-supervised learning

1st, you need to add continuous check-pointing of your weights

then on an alert a domain expert needs to verify if it was a true alert, if yes, rollback training to the weights on the checkpoint before the alert was triggered, otherwise just continue, next time likelihood of a false positive is less

note: this system works only for stationary data


# syntax error, lambda notation python 2.7 vs 3.x

`result_array_ts = result_rdd.map(lambda (ts,voltage): ts).collect()`
SyntaxError: invalid syntax 

Please use either python 2.7 or change the syntax to:

`result_array_ts = result_rdd.map(lambda ts_voltage: ts_voltage[0]).collect()`

`result_array_voltage = result_rdd.map(lambda ts_voltage: ts_voltage[1]).collect()`

# How can I change the region from UK/London to US South/Dallas?
It is not officially supported in a free account but Jean-Thierry BONTINCK found out the following solution:

_But I've found a way to solve that. First I've deleted all the resources created so far. Then I went into Account, Organization Cloud Foundry, click in the only item, then add a new space located in US South and delete the old one (that was in UK). It needs some time to refresh (a couple of hours) and after that, I was able to re-create a new Watson Studio Lite, then a new project and add some Spark resource without issue._

#I am just starting it today. But it says I have to submit the first week assignment in 1 min. When does then next schedule start?

You can join and switch sessions and taking you credit over the sessions so no need to worry

# I have imported spark as a service into my project but I am still getting the Sparksession is not defined error. Any help is appreciated. 

you need to select the spark service runtime when creating or importing a notebook

# Something went wrong, please have a look at the reponse of the grader
-------------------------
{"errorCode":"assignmentSlugMismatch","message":"Token is for a different assignment.","details":{"learnerMessage":"You used a token for \"Anomaly Detection\" in \"Applied AI with DeepLearning\". Please use a token for the assignment you are submitting."}}

I guess you have confused token and secret - please only change the secret with the token you've obtained from the course website and restore the rest to the previous values

# No module named ibmos2spark

The grader looks for a string `#axx` in the notebook, this sometimes gets re-written to something like `# #axx`; please make sure you don't change it and leave this line exactly as it was...

In case you are encountering this issue within a Watson Studio Notebook or outside IBM Cloud please run these commands in a cell:

!git clone https://github.com/ibm-watson-data-lab/ibmos2spark.git  
!cp -r ibmos2spark/python/ibmos2spark .

# Kernel Error while starting a notebook
If you see any runtime getting created under environments tab, just delete it, then re-try (e.g. refresh the page)


# how do i stop the kernel, and how to make sure it is not running?

got to the assets tab of your project (closing the notebook first)

in the notebooks table find your notebook

find the 3 vertical dots on the left hand side and open the menue by clicking on it

select stop kernel (hint: sometimes you need to wait for 2-3 seconds until the option appears)

# I'm not able to find the add notebook option in add to project "thing" (button)

Maybe you are missing the Watson Studio service, to add/verify click on your avatar top right=>Profile and Settings=>Apps=>Make sure the "Watson Studio Lite Plan" is added or add it, reload your page

# 'JavaPackage' object is not callable
If you see this error in a SystemML notebook, please make sure that you've restarted your kernel and you execute the code snipped to verify that you are on SystemML v2

# I have a problem with the user interface from Coursera, e.g. buttons not working etc..
Please try different browsers or computers, private browser windows or clear cache, if problem persists, please open a ticket with coursera https://www.coursera.org/about/contact

# Usage limit reached
The 1 vCPU core / 4 GB main memory run-time is free forever, so you can use it as much and long as you want. All other run-times consume capacity unit hours (CUH) of which you have 50 for free each month. For using Apache Spark, please follow Video 5 on the [Environment Setup](https://github.com/IBM/coursera/wiki/Environment-Setup) page so that it only consumes one capacity unit per hour. If you've used up all CUH, you need to either upgrade your account, wait or open a new account using a different email ID here https://ibm.biz/coursera