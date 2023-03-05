One of the constant things I monitor with this app is the data storage consumed. Left unchecked, the Trail Tracker managed package will create ~1,800 records, which can quickly become a problem considering that Trailhead Playgrounds (like the one that hosts this app) only have 5 mb of data storage.

When determining storage consumption, Salesforce achieves a rough estimate by counting each record as 2 kb. Taking the number stated earlier into account, the Trail Tracker managed package can take up `1,800 * 2 kb = 3.6 mb` of storage by itself, effectively consuming ~70% of the playground's storage by itself.

The StorageManagement package contains code to delete unneeded records of Trail Tracker's User Badge, Badge, Trail, Debug Log, and Trailmix objects on a daily basis.

As the number of RecommendedBadges own records have increased, I've recently added the following code block to the [StorageManagementServiceImplementation class](https://github.com/learnbenlearn/RecommendedBadges/blob/main/StorageManagement/main/default/classes/StorageManagementServiceImplementation.cls):

```java
try {
    orderedSObjects.add(Schema.describeSObjects(new List<String>{'ScratchOrgInfo'})[0]);
    sObjectsToClean.put(
        Schema.describeSObjects(new List<String>{'ScratchOrgInfo'})[0],
        Database.query(SELECT Id FROM ScratchOrgInfo WHERE Status != \'Active\'')
    );
} catch(NoAccessException e) {
    // ignore - better pattern than this?
}
```

This adds [ScratchOrgInfo](https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_scratchorginfo.htm) records describing expired/deleted scratch orgs to a collection of records that will be deleted. The normal way of retrieving the DescribeSObjectResult for an sObject (Schema.SObjectType._ObjectName_) causes issues when deploying to an org that isn't a Dev Hub (like a scratch org). Because the ScratchOrgInfo object doesn't exists in non-Dev Hubs, this method would reference a non-existent member variable of the Schema.SObjectType class - a compile-time error that prevents the code from deploying.

To get around this, I debated between the try-catch approach shown above and using a conditional to check if the ScratchOrgInfo key was in the map returned by the [Schema.getGlobalDescribe()](https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_schema.htm#apex_System_Schema_getGlobalDescribe) method. Because this method returns a map of all sObjects in the org, I had a hunch that it would be a much less efficient implementation (even if it looked more visually appealing).

So I decided to create a rudimentary test class to experiment: 

```java
@isTest
private class ScratchOrgInfoAccessTest {
    @isTest
    private static void tryCatch() {
        try {
            System.debug(Schema.describeSObjects(new List<String>{'ActiveScratchOrg'}));
        } catch(NoAccessException e) {
            System.debug('exception caught');
        }
    }

    @isTest
    private static void globalDescribe() {
        System.debug(Schema.getGlobalDescribe().get('ActiveScratchOrg'));
    }
}
```

The tryCatch() method ran in 3 ms, while the globalDescribe() method took 189 ms. With such a stark difference (even larger than I was expecting), I decided to implement the try-catch solution without further deliberation although I have a note to find a cleaner way of implementing this approach on my to do list.