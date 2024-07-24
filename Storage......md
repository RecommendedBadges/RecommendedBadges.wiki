I used to need to constantly monitor the consumed data storage with this app. Left unchecked, the Trail Tracker managed package will create 2,000+ records, which can quickly become a problem considering that Trailhead Playgrounds (like the one that hosts this app) only have 5 MB of data storage.

When determining storage consumption, Salesforce achieves a rough estimate by counting each record as 2 kb. A generous estimate then would be that the Trail Tracker managed package can take up `2,000 * 2 kb = 4.0 mb` of storage by itself, effectively consuming ~80% of the playground's storage on its own.

The StorageManagement package used to contain code to delete unneeded records of Trail Tracker's User Badge, Badge, Trail, Debug Log, and Trailmix objects on a daily basis.

After having that imperfect solution that kicked the can down the road for a while, I implemented a [second Trailhead Playground](https://github.com/RecommendedBadges/TrailTrackerProvider) to host the Trail Tracker managed package. This Trail Tracker Provider (the second playground) provides the Badge and Trail information as needed to the original org through calls to the standard Salesforce REST API.

Although I evaluated using Salesforce Connect, I decided against it because I didn't want to consume API calls every time a Recommended Badge or Recommended Trail is viewed. Rather, this could be more efficient by initially calling out for the values of what were previously cross-object formula fields whenever a Recommended Badge/Recommended Trail is created and when it's updated (if the update which Badge/Trail, respectively, is "related"). From there, Trail Tracker Provider could push updates to tracked fields as needed.

The general setup is shown in the following flowcharts. The two main use cases are pulling this information when a new Recommended Badge/Recommended Trail is created (first image) and updating children Recommended Badges/Recommended Trails when the parents are updated by the Trail Tracker app (second image).

![Create (Recommended Badge_Recommended Trail)](https://github.com/user-attachments/assets/0bdc589c-48c6-4867-a05c-ea58aed0fca4)

![Update (Trailhead Sync)](https://github.com/user-attachments/assets/ce0c42c8-9c06-4937-81b3-549f5e009945)