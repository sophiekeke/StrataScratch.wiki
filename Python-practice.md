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

Filtered = posts[posts['likes']>0]
Filtered['rank'] = Filtered.groupby('channel_id')['likes'].rank(method='min',ascending = False)
Result = Filtered[Filtered['rank']<=3]
Output = Result.merge(channels[['channel_id','channel_name']],
on='channel_id',
how='left')

Output[['channel_name','post_id','created_at','likes']]


