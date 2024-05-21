One of the constant things I monitor with this app is the data storage consumed. Left unchecked, the Trail Tracker managed package will create ~1,800 records, which can quickly become a problem considering that Trailhead Playgrounds (like the one that hosts this app) only have 5 mb of data storage.

When determining storage consumption, Salesforce achieves a rough estimate by counting each record as 2 kb. Taking the number stated earlier into account, the Trail Tracker managed package can take up `1,800 * 2 kb = 3.6 mb` of storage by itself, effectively consuming ~70% of the playground's storage by itself.

The StorageManagement package contains code to delete unneeded records of Trail Tracker's User Badge, Badge, Trail, Debug Log, and Trailmix objects on a daily basis.

----

<h2>Update (Mar 2023)</h2>

So I've been thinking about a more sustainable/resilient solution to this problem for a while and recently decided to stop kicking the can down the road. Both because this is a problem that I want to solve, but also because the Recommended Badges app is quickly approaching the limits of how far I want to push the current "solution".

After some evaluation, I decided that the best approach would be using a second Trailhead Playground to host the Trail Tracker managed package which would then provide Badge and Trail information as needed to the original org through Salesforce Connect. As long as this stays under Salesforce's API call limits, it will sort of double the storage available to the Recommended Badges app.

Unfortunately, this isn't quite as simple as just making an external data source with the [Salesforce Connect Cross-Org Adapter](https://help.salesforce.com/s/articleView?id=sf.salesforce_connect_xorg.htm&type=5), syncing/validating, and calling it a day.

The current data model relates Badges/Trails to categories by way of junction objects (Recommended Badge and Recommended Trail, respectively) that have a lot of formula fields to copy information from the parent without needing to query for it. External objects don't support formula fields (not surprised, that sounds like it'd consume a lot of API calls). So my implementation for this is going to involve custom trigger/webservice code on both the provider and subscriber (original) orgs to get this same information in the new landscape.

From diagramming/planning, I've identified the necessary custom code in the flowcharts that follow (where a red box denotes code in the subscriber and a blue box denotes code in the provider). The two main use cases are pulling this information when a new Recommended Badge/Recommended Trail is created (first image) and updating children Recommended Badges/Recommended Trails when the parents are updated by the Trail Tracker app (second image).

![Create (Recommended Badge_Recommended Trail)](https://user-images.githubusercontent.com/38740610/227037929-6776455c-ebf1-4d40-9c36-72085b5fda15.png)

![Update (Trailhead Sync)](https://github.com/RecommendedBadges/RecommendedBadges/assets/38740610/d25d1273-a472-4c5b-a06e-916900d9c858)

I think this is going to be a fairly heavy lift and I'll definitely have to develop some new skills for it, but overall I think it will be a good change because (a) I'll finally stop kicking the can down the road on this, (b) I'm planning to implement a trigger handler framework as part of this and it will be good to become more knowledgeable about those, and (c) this will be a fair amount of net new code to use as a base for playing around with the [ApexDox VS Code extension](https://marketplace.visualstudio.com/items?itemName=PeterWeinberg.apexdox-vs-code).
