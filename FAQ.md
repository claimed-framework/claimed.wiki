# Why is the setup of the learning environment so complicated?

Using a complex cloud environment is complicated. Initially, we thought that learners this way get a real feeling how Data Science projects in the Cloud look like. But we've received quite a few complaints, therefore we have removed all requirements for generating data and provide all notebooks to point to a data source with pre-poulated data

# Where do I get Apache Spark from?

Please use the built-in Apache Spark Environment and please DO NOT USE the IBM Analytics Engine.

Our main issue is that the Spark 2.3 environment consumes 1.5 capacity unit hours which you only have 50 free per month. We are currently working with IBM to fix this for the coursera courses

Please refer to this video for getting a detailed explanation on environment setup where we explain how to bring down the consumption to 1 capacity unit hour. (Video 5 and 6)
https://github.com/IBM/coursera/wiki/Environment-Setup



# How do I share a GIST of my notebook

First of all, you don't need to share a GIST, you can also use the built-in share functionality in Watson Studio. 

- Just make sure you got to File->Save Version first. 
- Then click in the share icon and select the "All content, including code" checkbox. 
- Then share the link displayed, but please be aware that always the latest saved version of the notebook is shared, so in case you want to share changes please save a new version. 

Alternatively, you can share a GIST. 

- In IBM Watson Studio (dataplatform.cloud.ibm.com) open the notebook causing trouble
- Then click on File->Download as->Notebook (.ipynb)
- Then open this file in a text editor. Open https://gist.github.com/
- Paste the contents into the text area
- Finally assign a name ending with .ipynb and click on "create secret gist".

Then share the link to the GIST in the forum


# Account activation email ends up in spam filter
I am trying to create an account on the IBM Cloud and when it sends out an email to confirm the account I don't get it. I assume my spam filter is filtering out. For those of you who have not deleted the confirmation email could you tell me the address it came from so I can enter that into the allowed list on the filter.

=> no-reply@cloud.ibm.com


# The peer review takes a long time, my subscription is about the expire

On a regularly basis (e.g. every week or so) I'm assessing the last submissions which didn't get 3 reviews within the last 2 weeks. In case this takes to long for you (e.g. subscription expires) please ping us in the forum. Worst case please file a ticket with coursera afterwards and let us know the ticket number so we can support the case with coursera

# Usage Limit Reached (of Watson Studio Runtime)

Currently there is only one free runtime environments available. The non-spark 1 CPU/4 GB RAM runtime without Spark. The latter is ok for the AI course except week 4. For all other courses please stick with Spark 2.3 and reconfigure the environment to use only one worker as explained here https://github.com/IBM/coursera/wiki/Environment-Setup page Video 5 and 6.

Good news:
We have an experimental way of setting up an Apache Spark notebook in standalone local mode or the non-spark 1 CPU/4 GB RAM runtime without Spark in case you can't continue with the cluster version IBM provides (just add the following block on top of your notebook):
https://youtu.be/jWC1EbVtF3E
https://dataplatform.cloud.ibm.com/analytics/notebooks/v2/745668f3-4e31-46ea-b05f-86cae660fa4f?projectid=8a26804f-badc-4712-b5b6-10e02957b9a5&context=wdp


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

#I am just starting it today. But it says I have to submit the first week assignment in 1 min. When does then next schedule start?

You can join and switch sessions and taking you credit over the sessions so no need to worry

# NameError: name 'spark' is not defined

please make sure you are running in an Apache Spark notebook
Please have a look on video 5 and 6 here https://github.com/IBM/coursera/wiki/Environment-Setup

# Something went wrong, please have a look at the reponse of the grader
-------------------------
{"errorCode":"assignmentSlugMismatch","message":"Token is for a different assignment.","details":{"learnerMessage":"You used a token for \"Anomaly Detection\" in \"Applied AI with DeepLearning\". Please use a token for the assignment you are submitting."}}

I guess you have confused token and key - please only change the token with the token you've obtained from the course website and don't change key



# how do i stop the kernel, and how to make sure it is not running?

got to the assets tab of your project (closing the notebook first)

in the notebooks table find your notebook

find the 3 vertical dots on the left hand side and open the menue by clicking on it

select stop kernel (hint: sometimes you need to wait for 2-3 seconds until the option appears)



# 'JavaPackage' object is not callable
Systemml is not install edproperly, please follow the instructions, especially video 5 and 6

https://github.com/IBM/coursera/wiki/Environment-Setup

make sure you are in a spark notebook, e.g. by executing :

`spark.__version__`

this should give you back 2.3.0 or so

then please also have a look at the top of the notebook - you need to upgrade systemml and also restart the kernel then

I've provided checking code to make sure you are on the correct version

# I have a problem with the user interface from Coursera, e.g. buttons not working etc..
Please try different browsers or computers, private browser windows or clear cache, if problem persists, please open a ticket with coursera https://www.coursera.org/about/contact - in case you can't find a way to contact them please use https://learner.coursera.help/hc/en-us/articles/360024928831-Chat-with-us and the chat box bottom right

# Usage limit reached
The 1 vCPU core / 4 GB main memory run-time is free forever, so you can use it as much and long as you want. All other run-times consume capacity unit hours (CUH) of which you have 50 for free each month. For using Apache Spark, please follow Video 5 on the [Environment Setup](https://github.com/IBM/coursera/wiki/Environment-Setup) page so that it only consumes one capacity unit per hour. If you've used up all CUH, you need to either upgrade your account, wait or open a new account using a different email ID here https://ibm.biz/coursera. Hint: You can get one way email addresses from various providers like https://temp-mail.org

# invalid Email Or Token
Please make sure you only change email and token variables and not the key variable. Please make sure you obtain the token from the coursera's grader page

# Something went wrong, please have a look at the reponse of the grader

{"errorCode":"assignmentSlugMismatch","message":"Token is for a different assignment.","details":{"learnerMessage":"You used a token for \"Week 1 Programming Assignment 2\" in \"Fundamentals of Scalable Data Science\". Please use a token for the assignment you are submitting."}} "

Please make sure you've obtained the submission token from the correct coursrea programming assignment page

# how do I post assignments to the grader?
I've created a video for you explaining this :)
https://www.youtube.com/watch?v=GcDo0Rwe06U

# I don't have option for adding a notebook in IBM Watson Studio
1. open dataplatform.cloud.ibm.com
1. Please click on the circle icon top right corner
1. Click on "Profile and Settings"
1. Click on the "Apps" tab
1. Please verify that you have a (free, never expiring) Watson Studio subscription (by choosing the "Lite" plan)

# Failed to Start the Kernel
you have to hover over the "not trusted field" and select "trust" in order to successfully run the notebook

# I already have an existing IBM Cloud account, do I need to create a new one?
please go ahead and use the existing one, one thing, IBM changed from a trial model to a freemium model, this means, your account now doesn't expire anymore, if this is the case with your old one, please go ahead and use the old one, in case your old account expire(s)(d), just create a new one using a different email id =>

http://ibm.biz/coursera

If you use the link above, it counts towards Coursera and helps to support our courses :)

# Why are we still teaching DeepLearning4J and SystemML in this course?
By the time we've created the course the deep learning framework landscape was much more hybrid. Nowadays mainly TensorFlow/Keras and PyTorch are used. Therefore, we are removing DeepLearning4J and SystemML in the next version of this course. This means scaline DeepLearning on Apache Spark is getting a bit harder. We've had some fun with Elephas, so you can have a look. It runs Keras on Spark: https://github.com/IBM/coursera/blob/master/coursera_ai/week4/elephas_example.ipynb. Most clusters are training Deep Learning using Horovod or TensorFlow Parallel Training though. 

# I have completed all 4 coursed of the the Advanced Data Science Specialization and received individual badges for each course. But I have not received the specialization badge yet. 

This can take up to one month. If it takes longer, please let us know...

# I don't see an option to add a notebook
1st, please make sure you've created a project in Watson Studio. Then, sometimes this happens. Please go to your initials top right, then on "profiles and settings", then on "Apps". Then please add the "Watson Studio" in the "lite" plan

# I'm feeling lost and confused, please help me!
We fully understand that we expect a lot and that we throw a lot of information at you. We often get questions like: "I'm feeling lost and confused, please help me!" - This actually doesn't help. We need to know WHERE EXACTLY you feel lost and confused. So please tell us in which video or exercise. In case you have a problem with a notebook, please share it => https://github.com/IBM/coursera/wiki/FAQ#how-do-i-share-a-gist-of-my-notebook Please also include screenshots if necessary...  

# No module named 'rklib'
please execute all cells top to bottom in the correct order. In case you are not using Watson Studio please either install the "wget" command or download rklib manually