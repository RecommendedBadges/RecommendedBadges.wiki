The app uses a few of the custom objects included with the [Trail Tracker](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000EFpAtUAL) AppExchange app made by Salesforce Labs, as well as three custom objects created specifically for the application, which are:

- **Recommended_Badge_Mix__c**: The primary object of the app. Holds custom "trailmixes", but without reflection back to Trailhead (presently) and with a more fluid user interface built on top.
- **Recommended_Badge__c**: Serves as a junction between trailheadapp__Badge__c (which the Trail Tracker app populates with all Trailhead badges) and Recommended_Badge_Mix__c.
- **Recommended_Trail__c**: Serves as a junction between trailheadapp__Trail__c (which the Trail Tracker app populates with all Trailhead trails) and Recommended_Badge_Mix__c.

<p align="center"><img src="https://github.com/learnbenlearn/RecommendedBadges/blob/main/RecommendedBadges_ERD.png"></p>