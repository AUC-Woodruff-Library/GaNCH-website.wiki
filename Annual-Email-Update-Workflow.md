The GaNCH website has a semi-automated mailer that will send pre-formatted messages to _every_ email address stored locally on the GaNCH website.

### Before you begin:
* ___This tool should only be used once per year___, to avoid spamming the NCH organizations.
* This annual email update will only go out to organizations who *publicly* supply email addresses on their websites -- many organizations do not supply an email address publicly on their websites (i.e., they only supply a web form for sending email messages to the organization). Therefore, the email blast is a low-effort way to reach many organizations easily to check for updates.  We do not expect a manual review of *every* organization on the GaNCH list.
* The email blast is sent from GALILEO's email servers, but the reply-to email address is ganch.project@gmail.com .  Any bounced messages will be received at this address for follow-up.
* Note that this workflow requires you to log into three different websites (Wikidata, GaNCH, and Gmail) and do general web research, all at the same time.  Work carefully to avoid making mistakes.

### Workflow:
1. [Create a Wikidata account](https://www.wikidata.org/w/index.php?title=Special:CreateAccount&returnto=Wikidata%3AMain+Page). You'll stay logged in with this account while you edit Wikidata to keep all your edits recorded together.
#### Sending the email blast
2. Login to the GaNCH website at: https://ganch.auctr.edu/login *(Contact Cliff or Mandy for the login credentials)*
3. Go to the Recipients page: https://ganch.auctr.edu/recipients
4. Click on the blue "Send Reminders" link
5. Confirm! to send the email blast
#### Reviewing bounced messages & responses
6. Log into Gmail using the ganch.project@gmail.com account *(Contact Cliff or Mandy for the login credentials)*
7. Look at each bounced email (i.e. "Undeliverable:", "Delivery Status Notification (Failure)", etc.)
8. For each bounced email, review the organization's website / Facebook to see if a new email address is listed 
    * If not, reach out via phone, Facebook DM, or Twitter DM to request an active email address for the organization
9. You may also receive email responses with information that needs to be updated. (see step 14)

#### Removing out-of-date email addresses
10. If the website / Facebook no longer lists *any* email addresses, delete the statement "e-mail address ([P968](https://www.wikidata.org/wiki/Property:P968))" from the organization's Wikidata item
    * To do this, in Wikidata, scroll to “email address” and click "edit" then “remove” (icon with trash can).

<kbd> ![Click on Edit](https://github.com/AUC-Woodruff-Library/GaNCH-data/blob/master/docs/images/annual_email_update_workflow_01.png) </kbd>

<kbd> ![Click on Remove](https://github.com/AUC-Woodruff-Library/GaNCH-data/blob/master/docs/images/annual_email_update_workflow_02.png) </kbd>

#### Adding a dissolved date and reference for a dead organization
11. Check the organization's website, Facebook, and the [Georgia Corporations Business Search](https://ecorp.sos.ga.gov/BusinessSearch/) to see if the organization has dissolved
    * If the organization is dissolved, add a "dissolved, abolished or demolished date ([P576](https://www.wikidata.org/wiki/Property:P576))" statement on the Wikidata item to indicate that the organization no longer exists (examples: [Atlanta Heritage Row](https://www.wikidata.org/wiki/Q96464881), [Dawn of Time Museum](https://www.wikidata.org/wiki/Q96607858))

<kbd> ![Add dissolved date](https://github.com/AUC-Woodruff-Library/GaNCH-data/blob/master/docs/images/annual_email_update_workflow_03.png) </kbd>

12. Use the [Wayback Machine](https://web.archive.org/save/) to get a snapshot of the web page that shows the date that the organization dissolved.  Add that Wayback link as a Reference link to show where you found out that the organization is dissolved. **2023 Note:** The [Georgia Corporations Business Search](https://ecorp.sos.ga.gov/BusinessSearch/) now blocks the Wayback Machine and archive.today. If you need to cite GCBS, use the plain URL (i.e. "https://ecorp.sos.ga.gov/BusinessSearch/BusinessInformation?businessId=825842"), and a Retrieved date.  See below.

    Go to the Wayback Machine website and paste the URL you want to snapshot.  Click Save Page.
    <kbd> ![Paste the url of the evidence web page and click Save](https://github.com/AUC-Woodruff-Library/GaNCH-data/blob/master/docs/images/annual_email_update_workflow_04.png) </kbd>

    Next 1) right-click the snapshot URL and 2) left-click on Copy Link
    <kbd> ![Right-click the snapshot URL and click on Copy Link](https://github.com/AUC-Woodruff-Library/GaNCH-data/blob/master/docs/images/annual_email_update_workflow_05.png) </kbd>

    Back on Wikidata, 1) click on "add reference", then 2) add a reference URL with 3) the snapshot URL, and 4) click on publish
    <kbd> ![Back on Wikidata, click on "add reference", then add a reference URL with the snapshot URL, and click on publish](https://github.com/AUC-Woodruff-Library/GaNCH-data/blob/master/docs/images/annual_email_update_workflow_06.png) </kbd>

    **Note:** If you can't get a Wayback Machine snapshot, just include 1) the regular URL for the Reference URL and 2) a Retrieved date.
    <kbd> ![If you can't get a Wayback Machine snapshot, include the regular URL and a retrieved date](https://github.com/AUC-Woodruff-Library/GaNCH-data/blob/master/docs/images/annual_email_update_workflow_06b.png) </kbd>

13. Add the word "former" to the beginning of the Description field to help indicate that the organization is dissolved.

<kbd> ![Click on edit](https://github.com/AUC-Woodruff-Library/GaNCH-data/blob/master/docs/images/annual_email_update_workflow_07.png) </kbd>
<kbd> ![Type "former" at the beginning of the Description, then click on "publish"](https://github.com/AUC-Woodruff-Library/GaNCH-data/blob/master/docs/images/annual_email_update_workflow_08.png) </kbd>

#### Updating other record information
14. If you find updated information (either from an email response or by looking at an organization's website/Facebook), update the information in Wikidata and include a Wayback Machine snapshot reference URL (step 12 above). 