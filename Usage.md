##Session
TBD


##Extending Android SDK

###Entry Points

####HTTP Request
* AlfrescoSession.HTTP_ACCEPT_ENCODING
* AlfrescoSession.HTTP_ACCEPT_LANGUAGE
* AlfrescoSession.HTTP_CHUNK_TRANSFERT
* AlfrescoSession.HTTP_INVOKER_CLASSNAME

####Services
* AlfrescoSession.ONPREMISE_SERVICES_CLASSNAME
* AlfrescoSession.CLOUD_SERVICES_CLASSNAME
* AlfrescoSession.AUTHENTICATOR_CLASSNAME

###Snippet
```java
Create an OnPremise Alfresco Session + define a custom ServiceRegistry :
HashMap<String, Serializable> settings = new HashMap<String, Serializable>(1);
settings.put(AlfrescoSession.ONPREMISE_SERVICES_CLASSNAME, "custom.package.name.of.your.custom.service.registry.CustomServiceRegistry" );
RepositorySession session = RepositorySession.connect("http://hostname:port/alfresco", "username", "password", settings);
CustomServiceRegistry serviceRegistry = (CustomServiceRegistry)session.getServiceRegistry();
CustomService service = serviceRegistry.getCustomService();
```

### More information
[CustomServiceRegistry](https://github.com/alfresco/alfresco-android-sdk/blob/master/samples/alfresco-mobile-android-samples-extension/src/main/java/org/alfresco/mobile/android/extension/api/services/CustomServiceRegistry.java)
[CustomServiceRegistryImpl](https://github.com/Alfresco/alfresco-android-sdk/blob/master/samples/alfresco-mobile-android-samples-extension/src/main/java/org/alfresco/mobile/android/extension/api/services/impl/CustomServiceRegistryImpl.java)
[CustomRatingsServiceTest](https://github.com/Alfresco/alfresco-android-sdk/blob/master/tests/alfresco-mobile-android-unit-test-api/src/org/alfresco/mobile/android/test/api/extension/CustomRatingsServiceTest.java)