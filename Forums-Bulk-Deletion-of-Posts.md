##Bulk deletion of forum topics

###Description
 * Occasionally a spammer hits our forums and creates several (sometimes hundreds) of topics usually advertising a product or service relating to off-topic or inappropriate content.

###Prerequisites
 * Administrator privileges are required for bulk deletion (moderator permissions are not enough)
 
###Steps
 1. If not already, navigate to https://lmms.io/forum/ and login
 1. Document the user's id (e.g. `johndoe`)
 1. Next, login to the Administration Control Panel (link at very bottom of page)
 1. Click Manage Users on the left pane
 1. Paste user's id (e.g. `johndoe`), Submit
   
   ![image](https://cloud.githubusercontent.com/assets/6345473/10370841/b2baa4a4-6dae-11e5-80f4-2efe88a5a1ca.png)

 1. Make sure the user's posts are all spam by reviewing them
   1. Look for the post count (e.g. `Posts:  17`)
   1. Click the number (e.g. `17`) to display posts
   1. If the user has valid posts, DO NOT PROCEED.  Ban user and hand-delete the spam instead.
   1. If the user DOES NOT have any valid posts, proceed.
 1. First, ban user by IP address via "Basic Tools", "Quick Tools", "Ban IP"
 1. Second, delete the user and posts via "Delete User" (bottom of page) click "Delete Posts"
 1. Navigate back to forum to verify posts have been deleted.