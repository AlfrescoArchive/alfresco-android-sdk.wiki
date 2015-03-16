**_NB : Alfresco Android SDK 1.4 has not been released yet and it's not available in our Maven Repository for the moment. You need to build it manually._**

# Welcome to the Alfresco Android SDK

## What Is Alfresco Android SDK ?
The Alfresco Android SDK includes a set of APIs and samples that allows developers to quickly build Alfresco-enabled applications. <br/>

This SDK provides functionality to connect to both on-premise and Cloud-based servers. Alfresco servers of version 4.0.x and above are supported. 

## Where can I find it ?

Download [the latest jar file][2] or [the latest Zip file][1] (client-api + dependencies)

or grab via Gradle:
```groovy
compile 'org.alfresco.mobile.android.sdk:alfresco-mobile-android-client-api:1.4.0'
```
or Maven:
```xml
<dependency>
  <groupId>org.alfresco.mobile.android.sdk</groupId>
  <artifactId>alfresco-mobile-android-client-api</artifactId>
  <version>1.4.0</version>
</dependency>
```

On Gradle/Maven cases you need to add a new Maven Repository defined by the URL 
```
https://artifacts.alfresco.com/nexus/content/groups/public/
```

## Usage

For usage instructions please see the [Usage](https://github.com/Alfresco/alfresco-android-sdk/wiki/Usage) wiki page.

## How to Build it ?

Details on building can be found on the [Getting Started](https://github.com/Alfresco/alfresco-android-sdk/wiki/Getting-Started) page of the wiki.

## Where is the documentation ?

Full documentation, including getting started instructions can be found on [Alfresco Documentation website](http://docs.alfresco.com/mobile_sdk/android/concepts/mobile-sdk-android-intro.html).

More information can be found on our [developer portal](https://www.alfresco.com/develop), on our [website](https://www.alfresco.com/solutions/mobile-content-management), our [wiki](http://wiki.alfresco.com/wiki/Mobile) and [project wiki](https://github.com/Alfresco/alfresco-android-sdk/wiki).

## If I need help ?

If you are experiencing problems with the application or need help please consult the [Alfresco Mobile Forum](http://forums.alfresco.com/forum/end-user-discussions/alfresco-mobile).

If you spot a bug please, then please raise an issue in our [JIRA](https://issues.alfresco.com/jira/browse/MOBILE/) or directly on [Github](https://github.com/Alfresco/alfresco-android-app/issues?q=is%3Aopen+sort%3Acreated-desc)

Alfresco Customer can contact directly [Alfresco Support](http://www.alfresco.com/support) via the Alfresco Enterprise Network portal.

## How to Contribute ?

If you would like to contribute code you can do so through GitHub by forking the repository and sending a pull request.<br/>
When submitting code, please make every effort to follow existing conventions and style in order to keep the code as readable as possible.<br/>
Before your code can be accepted into the project you must also sign the Individual Contributor License Agreement (CLA).


## What's the code License ?


    Alfresco Mobile SDK

    Copyright © 2015 Alfresco Software, Ltd. and others.

    This product distribution is made available under the [Apache 2.0 license](http://www.apache.org/licenses/LICENSE-2.0.html).


## Contributors
We would like to particularly thanks our contributors

* Davi Garcia Pereira	 https://github.com/davigp

[1]:https://artifacts.alfresco.com/nexus/service/local/repositories/releases/content/org/alfresco/mobile/android/sdk/alfresco-mobile-android-client-api/1.4.0/alfresco-mobile-android-client-api-1.4.0.jar
[2]: http://dl.alfresco.com/release/mobile/androidsdk-1.4.0/alfresco-android-sdk-1.4.0.zip