# What it does 

HgDocQScan is an application which easily and efficiently manage the family medical records and share it with the doctor.

* Able to add report by using camera
* Ability to sync medical report to google drive
* Add the image/pdf format report from folder/file to app
* Share multiple record with a doctor in a secure way
* Ability to manage reports
* Keep Track of medical reports of all family members.

# Application component
***


The application has a two module.
* App component -
This is a main project where all project related code has been written.
* mupdflibrary-
This is a pdflibrary which is used to display pdf file within app.
You can found more about this on http://mupdf.com/.

# Database Table used in application
`DatabaseOpenHelper` class is a main class which is used to create database.
There are 4 table used in application.
## Member Table
This table contains all members data. Below is the detailed list of all fields.
* id- Auto generated member id
* name- Member Name
* dob- Member date of birth
* Height- Member's height
* Weight- Member's Weight
* blood_grp- Member's blood group.
* address- Member's address
* allergies- Member's allergies
* medical_history- Member's Medical History
* photo- Path of member's image
* folderid- This field indicates google drive folder id for that particular member.

##  Image_Table- Report Main Table
This table is responsible for storing report record. This table has below field.
* id-unique id
* name-report name
* date- report date
* purpose-report purpose
* comments- comments in report
* speciality- report speciality
* hospital- hospital name 
* mem_id- It indicates whose report is this.
* image_address- It contains path for a report image/pdf.
* img_type- It indicates whether or not report is pdf or image
* drive_id- It indicates a google drive id of that particular report.
* resource_id- It indicates goolge_resource id of that particular report.
* is_uploading- It indicates whether or not report is being uploading or not.
* medical_id- It indicates medical id of report

## ReportShare Table
This table store all information about shared report data. whenever user share any report to the doctor, app stores that particular report data into this table with below data.
* id- auto generated id
* rep_id- Report Id which is being shared
* share_from- This field save data like who is sharing report.
* share_to- This field save data like with whom report is being share. Generally doctor's email address come here.
* revoke_time-This field contains time to revoke share access.

## Report_Prefrence Table

This table contains last entered user data into report to make it autopopulate for next time user add any new report.
This table contains below useful information.
* col_id- Auto generated column id
* mem_id- Member id for whom this data is being saved
* disease- Last enter disease name
* speciality- last entered speciality name
* hospital- Last entered hospital name
* medical_id- Last entered medical ID

# Application configuration.
This section explain how to change terms and condition text, copy right text and about text into application.
## How to change Terms & Condition text
Terms and conditions are available to change in strings.xml file under `<string name="eula_string">` field. Ju..st open string.xml file and search for <string name="eula_string"> this string. You can find terms and conditions text there. Change it according to your wish.
## How to change copyright text
Go to fragment_about.xml file inside layout folder. THen search for below xml code.

`<TextView
                        android:layout_width="match_parent"
                        android:layout_height="match_parent"
                        android:layout_marginTop="3dp"
                        android:gravity="center_horizontal"
                        android:text="Copyright (c) 2016 healthcare-gigs.All rights reserved."
                        android:textColor="@android:color/black"
                        android:textSize="15sp" />`

Here you can change copy right text value.
## How to change about text
Go to fragment_about.xml file and you can see that all about text is hard coded over there. Change it as per your convenience. 

# How to publish app to google store.
To publish app in google store, you need to have developer account and apk file. Below are some useful links that explain step by step guide to upload app to play store.
* [Official Google Step by step process ](https://support.google.com/googleplay/android-developer/answer/113469?hl=en)
* [Google Developer Console where you will upload app](https://play.google.com/apps/publish/signup/)
* [Another Step by step guide to publish your app](http://www.androidauthority.com/publishing-first-app-play-store-need-know-383572/)

# How to build/Compile app
Here is a step by step guide to build application.
* First download and install latest android studio.
* Import hgdocqscan project into studio.
* Once project imported, it will automatically download all necessary library and needed build tools from internet and after that you will get message like "Build Successful". 
* Now you need to connect build apk. You can follow this link on how to build and install app directly into device/emulator. Link : [Build/Run App](https://developer.android.com/training/basics/firstapp/running-app.html)
 
# How To Update Google Drive Key

For updating google drive key, you need to have keystore file. I have created keystore file and placed it into app folder. You can navigate to HGDocQScan\app folder. Here You will file keystore.jks file. This is a same file which is used to sign production apk and to create a google drive key. Note that you need to use same keystore file for drive key generation and application sign in. If you dont do this then your drive functionality will not work.

So to generate api key navigate to https://console.developers.google.com and login with hgdocqscan@gmail.com account. Now you need to select HGDocQScan Project. Now from left panel select credentials menu. You will see list of credentials here. Now scroll down to bottom of the page and you will see credential name with 'Android Client 1'. Select it and edit it.

* Now you will edit this section only if you wish to build your application with other than my given keystore file. If you created your own keystore then you need to generate sha1 from it and paste it in this field. To generate sha1 navigate to java/jdk/bin folder. Open command prompt and paste this line keytool -exportcert -keystore path-to-debug-or-production-keystore -list -v. here you need to pass your own key store path. it will ask for password. You need to enter nirav.123 as a password. It will provide you sha1 and you will paste that sha1 in this credential field.

**Note: You no need to do any of this thing until and unless you want to build this project with other keystore. I have already created keystore and placed it into app folder. I have already completed all these steps and app is working fine with this keystore. So no need to change this. THis explanation is just for your reference.**

You can find more about this at https://developers.google.com/drive/android/get-started.


















