One of the constant things I monitor with this app is the data storage consumed. Left unchecked, the Trail Tracker managed package will create ~1,800 records, which can quickly become a problem considering that Trailhead Playgrounds (like the one that hosts this app) only have 5 mb of data storage.

When determining storage consumption, Salesforce achieves a rough estimate by counting each record as 2 kb. Taking the number stated earlier into account, the Trail Tracker managed package can take up `1,800 * 2 kb = 3.6 mb` of storage by itself, effectively consuming ~70% of the playground's storage by itself.

The StorageManagement package contains code to delete unneeded records of Trail Tracker's User Badge, Badge, Trail, Debug Log, and Trailmix objects on a daily basis.

----

<h2>Update (Mar 2023)</h2>

So I've been thinking about a more sustainable/resilient solution to this problem for a while and recently decided to stop kicking the can down the road. Both because this is a problem that I want to solve, but also because the Recommended Badges app is quickly approaching the limits of how far I want to push the current "solution".
![Update (Trailhead Sync)](https://user-images.githubusercontent.com/38740610/227037948-7781771c-dcd3-432c-871e-062dd890d94d.png)

![Create (Recommended Badge_Recommended Trail)](https://user-images.githubusercontent.com/38740610/227037929-6776455c-ebf1-4d40-9c36-72085b5fda15.png)
