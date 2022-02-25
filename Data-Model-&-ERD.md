The app uses a few of the custom objects included with the [Trail Tracker](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000EFpAtUAL) AppExchange app made by Salesforce Labs, as well as three custom objects created specifically for the application, which are:

- **Recommended_Badge_Mix__c**: The primary object of the app. Holds custom "trailmixes", but (presently) without reflection back to Trailhead and with a more fluid user interface built on top.
- **Mix_Category__c**: Holds categories of badges for a recommended badge mix.
- **Recommended_Badge__c**: Serves as a junction between trailheadapp__Badge__c (which the Trail Tracker app populates with all Trailhead badges) and Mix_Category__c.
- **Recommended_Trail__c**: Serves as a junction between trailheadapp__Trail__c (which the Trail Tracker app populates with all Trailhead trails) and Mix_Category__c.

<p align="center"><img src="https://github.com/learnbenlearn/RecommendedBadges/blob/main/RecommendedBadges_ERD.png"></p>