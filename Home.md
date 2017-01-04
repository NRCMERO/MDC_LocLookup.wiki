# Building a compatible ODK form

In order to allow [KoBoCollect](https://play.google.com/store/apps/details?id=org.koboc.collect.android) app get your area name from our MDC LocLookup app, here are the simple steps that you will need:

#### Account Setup

* Create an account at [Kobo](https://kobo.humanitarianresponse.info)
* Click **[ New ]** button, then choose **[ + new form ]**
* Fill all required fields then click **[ CREATE PROJECT ]** button
* Now you have an empty form. You can start adding questions by clicking on the **[ + ]** button
* Write the text of your question, say "Pickup your area name" and then click on **[ + Add Question ]** button
* You'll find many ways to allow the user enter the answer. In our case, you can simply choose **[ abc Text ]**
* Click on the settings icon **[ * ]** at the top of the icons list

[![Question](https://raw.githubusercontent.com/NRCMERO/MDC_LocLookup/master/LocLookup/screenshots/sc3.JPG)](https://raw.githubusercontent.com/NRCMERO/MDC_LocLookup/master/LocLookup/screenshots/sc3.JPG)

* Edit the field **Appearance (Advanced)** select **other** then type **ex:com.nrc.geoapp.getlocation** that way, KoBoCollect will find our app and fetch the area name from there.

* Save the form you've just created, by clicking on **[ Save ]** button at the top.

* Go back to the list of your forms and deploy your form. To do this, from **More Actions** menu choose **Deploy this project**

#### KoBoCollect App Setup

* Download [KoBoCollect](https://play.google.com/store/apps/details?id=org.koboc.collect.android) app on your phone.
* Find **General Settings** (from the app header, after showing the popup).
* Under URL, enter https://kc.humanitarianresponse.info
* Still in General Settings, enter your username and password
* Go back to the main screen and click **[ Get Black Form ]** button
* Choose your form, then click **[ Get Selected ]** button
* Back to the main screen, click **[ Fill Blank Form ]** button
* Choose your form and start answering the questions
* When you reach **Pickup your area name** click on the button below, which will launch our MDC LocLookup app and collect your area name from there