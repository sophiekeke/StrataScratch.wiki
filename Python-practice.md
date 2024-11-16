https://platform.stratascratch.com/coding/10539-user-activity-count?code_type=2
Meta
Count the unique activities for each user, ensuring users with no activities are also included.

The output should show each user's ID and their activity count, with zero for users who have no activities.

<img width="488" alt="image" src="https://github.com/user-attachments/assets/dce1c8b9-c45b-474b-845c-195086700d98">

import pandas as pd

result = user_profiles.merge(activity_log.groupby('user_id')['activity_type'].nunique(),
how='left',
on='user_id').fillna(0)
result[['user_id','activity_type']]


https://platform.stratascratch.com/coding/10538-top-posts-per-channel?code_type=2
Meta
Identify the top 3 posts with the highest like counts for each channel. Assign a rank to each post based on its like count, allowing for gaps in ranking when posts have the same number of likes. For example, if two posts tie for 1st place, the next post should be ranked 3rd, not 2nd. Exclude any posts with zero likes.

The output should display the channel name, post ID, post creation date, and the like count for each post.

<img width="571" alt="image" src="https://github.com/user-attachments/assets/ad186a1e-038a-41df-8b54-eead0e3e9e64">

import pandas as pd

Filtered = posts[posts['likes']>0]
Filtered['rank'] = Filtered.groupby('channel_id')['likes'].rank(method='min',ascending = False)
Result = Filtered[Filtered['rank']<=3]
Output = Result.merge(channels[['channel_id','channel_name']],
on='channel_id',
how='left')

Output[['channel_name','post_id','created_at','likes']]


https://platform.stratascratch.com/coding/10369-spotify-penetration-analysis?code_type=2
Meta
Market penetration is an important metric for understanding Spotify's performance and growth potential in different regions.

You are part of the analytics team at Spotify and are tasked with calculating the active user penetration rate in specific countries.

For this task, 'active_users' are defined based on the  following criterias:

last_active_date: The user must have interacted with Spotify within the last 30 days.

•    sessions: The user must have engaged with Spotify for at least 5 sessions.

•    listening_hours: The user must have spent at least 10 hours listening on Spotify.

Based on the condition above, calculate the active 'user_penetration_rate' by using the following formula.

•    Active User Penetration Rate = (Number of Active Spotify Users in the Country / Total users in the Country)

Total Population of the country is based on both active and non-active users.

​

The output should contain 'country' and 'active_user_penetration_rate' rounded to 2 decimals.

Let's assume the current_day is 2024-01-31.

<img width="602" alt="image" src="https://github.com/user-attachments/assets/6f354e8d-e81f-4786-a01e-74d165078d84">

`import pandas as pd`
`from datetime import datetime, timedelta`

`current_day = datetime(2024,1,31)`

`penetration_analysis['is_active_user'] = (penetration_analysis['last_active_date']> current_day - timedelta(days=30)) & (penetration_analysis['sessions']>=5) & (penetration_analysis['listening_hours']>=10)`

`penetration_analysis['is_active_user_flag'] = penetration_analysis['is_active_user'].astype(int)`

`result = penetration_analysis.groupby('country').agg(`
`active_user=('is_active_user','sum'),`
`total_user=('user_id','nunique')`
`).reset_index()`

`result['Active User Penetration Rate'] = result['active_user']/result['total_user']*100`

`result['Active User Penetration Rate'] = result['Active User Penetration Rate'].round(2)`
