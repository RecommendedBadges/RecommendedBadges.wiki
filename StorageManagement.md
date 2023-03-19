One of the constant things I monitor with this app is the data storage consumed. Left unchecked, the Trail Tracker managed package will create ~1,800 records, which can quickly become a problem considering that Trailhead Playgrounds (like the one that hosts this app) only have 5 mb of data storage.

When determining storage consumption, Salesforce achieves a rough estimate by counting each record as 2 kb. Taking the number stated earlier into account, the Trail Tracker managed package can take up `1,800 * 2 kb = 3.6 mb` of storage by itself, effectively consuming ~70% of the playground's storage by itself.

The StorageManagement package contains code to delete unneeded records of Trail Tracker's User Badge, Badge, Trail, Debug Log, and Trailmix objects on a daily basis.
