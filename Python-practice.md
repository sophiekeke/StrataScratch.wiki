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

