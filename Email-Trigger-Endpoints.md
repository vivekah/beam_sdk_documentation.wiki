All endpoints have the base URL "https://prod.sdk.beamimpact.com/api/v1" and must be called with the Authorization header:

    Authorization: Api-Key ********

where `********` is replaced by your existing Beam API key.

# GET `/email-triggers/`

Lists all email triggers

Takes no parameters

Returns:

status `200` OK

* `"community_progress_restart"` (dict) - A dictionary of community progress restart email trigger information, including
   * `"id"` (int) - The ID of the community progress restart email trigger
   * `"template"` (string) - The template ID or event name for the community progress restart email trigger
   * `"is_active"` (boolean) - Whether this email trigger is active
* `"user_progress_restart"` (dict) - A dictionary of user progress restart email trigger information, including
   * `"id"` (int) - The ID of the community progress restart email trigger
   * `"template"` (string) - The template ID or event name for the user progress restart email trigger
   * `"is_active"` (boolean) - Whether this email trigger is active
* `"community_progress"` (list) - A list of community progress email triggers, with their
   * `"id"` (int) - The ID of the community progress restart email trigger
   * `"template"` (string) - The template ID or event name for the community progress email trigger
   * `"percent"` (float) - The percentage progress needed to trigger this email
   * `"is_active"` (boolean) - Whether this email trigger is active
* `"user_progress"` (list) - A list of user progress email triggers, with their
   * `"id"` (int) - The ID of the community progress restart email trigger
   * `"template"` (string) - The template ID or event name for the user progress email trigger
   * `"percent"` (float) - The percentage progress needed to trigger this email
   * `"is_active"` (boolean) - Whether this email trigger is active


# PUT `/email-trigger/`

Updates existing or creates new email trigger

Requires form parameter:

- `"type"` (string) - The type of email trigger to update or add, choices are `"community_progress"`, `"community_progress_restart"`, `"user_progress"`, `"user_progress_restart"`

Takes optional form parameters:

- `"template"` (string, max length 100) - The template ID or event name for the email trigger
- `"percent"` (float, min value 0.0, max value 1.0) - The percentage progress needed to trigger this email, required for types `"community_progress"` and `"user_progress"`, ignored for types `"community_progress_restart"`, `"user_progress_restart"`
- `"is_active"` (boolean) - Whether this email trigger is active, defaults to `true` for new triggers, no default for existing triggers

Returns:

status `200` OK

`"<trigger type> email trigger was updated."` if existing trigger was updated

status `201` CREATED

`"<trigger type> email trigger was created."` if new trigger was created


# DELETE `/email-trigger/`

Deletes a given email trigger

Requires form parameters:
- `"type"` (string) - The type of email trigger to delete, choices are `"community_progress"`, `"community_progress_restart"`, `"user_progress"`, `"user_progress_restart"`
- `"email_trigger"` (int) - The ID of the email trigger to delete

Returns:

status `200` OK

`"<trigger type> was successfully deleted."`


# POST `/email-trigger/test/`

Triggers an email for testing purposes

Requires form parameter:

- `"recipient"` (string-email) - The email address of the test email's recipient

Takes optional form parameters:

- `"template"` (string) - The template ID or event name for the test email, defaults to `"Test"`
- `"global_properties"` (dict) - The global properties to include for the test email, defaults to empty

Returns:

status `201` CREATED
