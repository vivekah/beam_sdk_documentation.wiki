# Community Progress

Triggers when the percent of the community's progress bar is passed

Recipient: each of the users who contributed toward the current community goal of the nonprofit

You can have one version for each percent

### Dynamic Event Data included
* `"nonprofit"` (string) - The name of this nonprofit
* `"cause"` (string) - The name of this nonprofit's cause
* `"community_goal"` (string) - The goal description of this nonprofit's community goal
* `"community_goal_image"` (string-URL) - The URL of the image for this nonprofit's community goal
* `"times_completed"` (int) - The number of times the community has completed this nonprofit's community goal
* `"has_completed"` (boolean) - Whether the community has ever completed this nonprofit's community goal
* `"community_progress"` (int between 0 and 100) - the percent progress the community has made toward the current community goal of this nonprofit, **could be larger than the trigger percent** (e.g. if one large transaction pushed the progress from 69% past the 70% trigger to 71%, this would be `71`)
* `"community_progress_image"` (string-URL) - The URL of the image of a progress bar corresponding to `"community_progress"`

# Community Progress Restart

Triggers when the nonprofit's community goal is surpassed

Recipient: each of the users who contributed toward the recently surpassed community goal of the nonprofit

You can have one version

### Dynamic Event Data included
* `"nonprofit"` (string) - The name of this nonprofit
* `"cause"` (string) - The name of this nonprofit's cause
* `"community_goal"` (string) - The goal description of this nonprofit's community goal
* `"community_goal_image"` (string-URL) - The URL of the image for this nonprofit's community goal
* `"times_completed"` (int) - The number of times the community has completed this nonprofit's community goal
* `"first_time_completed"` (boolean) - Whether this is the first time the community has ever completed this nonprofit's community goal
* `"community_progress_image"` (string-URL) - The URL of the image of a progress bar that's complete

# User Progress

Triggers when the percent of the user's progress bar is passed

Recipient: the user who made progress

You can have one version for each percent

### Dynamic Event Data included
* `"nonprofit"` (string) - The name of this nonprofit
* `"cause"` (string) - The name of this nonprofit's cause
* `"user_goal"` (string) - The goal description of this nonprofit's individual goal
* `"user_goal_image"` (string-URL) - The URL of the image for this nonprofit's individual goal
* `"times_completed"` (int) - The number of times the user has completed this nonprofit's individual goal
* `"has_completed"` (boolean) - Whether the user has ever completed this nonprofit's individual goal
* `"user_progress"` (int between 0 and 100) - the percent progress this user has made toward the current individual goal of this nonprofit, **could be larger than the trigger percent** (e.g. if one large transaction pushed the progress from 69% past the 70% trigger to 71%, this would be `71`)
* `"user_progress_image"` (string-URL) - The URL of the image of a progress bar corresponding to `"user_progress"`

# User Progress Restart

Triggers when the nonprofit's individual goal is surpassed

Recipient: the user who surpassed their goal

You can have one version

### Dynamic Event Data included
* `"nonprofit"` (string) - The name of this nonprofit
* `"cause"` (string) - The name of this nonprofit's cause
* `"user_goal"` (string) - The goal description of this nonprofit's individual goal
* `"user_goal_image"` (string-URL) - The URL of the image for this nonprofit's individual goal
* `"times_completed"` (int) - The number of times the user has completed this nonprofit's individual goal
* `"first_time_completed"` (boolean) - Whether this is the first time the user has ever completed this nonprofit's individual goal
* `"user_progress_image"` (string-URL) - The URL of the image of a progress bar that's complete
