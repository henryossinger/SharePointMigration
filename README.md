# SharePointMigration

At the time of creation, SharePoint unfortunately does not have a good tool for moving a large number of items between SharePoint sites, besides manually moving chunks of items individually via the web UI. To automate this process (and save myself from spending hours clicking through the SharePoint web UI) I create a script that bulk moves items from 1 SharePoint folder location to another.

The point of this move was to move items to an archive site that are older than X date,  the script checks the items creation time and moves items that are older than the specified date. 

## Dealing with Duplicates

When SharePoint moves an item to another site, it essentially creates a copy on the site the item is being moved to and puts the item from the original site into the recycling bin. Items in the recycling bin still utilize storage within the tenant, and thus the storage utilization the original site is utilizing will essentially double based on how many items are being moved. There's a loop built into the script that removes items from the first and second stage recycling bin so that the tenant storage does not drastically increase while these moves are occurring. 
