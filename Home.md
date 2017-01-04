# Building a compatible ODK form

In order to allow [KoBoCollect](https://play.google.com/store/apps/details?id=org.koboc.collect.android) app get your area name from our MDC LocLookup app, these are the simple steps that you need:

#### Account Setup

* Create an account at [Kobo](https://kobo.humanitarianresponse.info)
* Click **[ New ]** button, then choose **[ + new form ]**
* Fill all required fields then click **[ CREATE PROJECT ]** button
* Now you have an empty form, you can start adding questions by clicking on **[ + ]** button
* Write the text of your question, say "Pickup your area name" and then click on **[ + Add Question ]** button
* You'll find many ways to allow the user enter the answer. In our case, you can simply choose **[ abc Text ]**
* Click on the settings icon **[ * ]** at the top of the icons list

![Question](https://raw.githubusercontent.com/NRCMERO/MDC_LocLookup/master/LocLookup/screenshots/sc3.JPG)

* Edit the field **Appearance (Advanced)** select **other** then type **ex:com.nrc.geoapp.getlocation**. That way KoBoCollect will find our app and fetch the area name from there.

* Finally, save the form you've just created, by clicking on **[ Save ]** button at the top.

#### KoBoCollect App Setup

* 