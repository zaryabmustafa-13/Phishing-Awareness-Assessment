# PHISHING AWARENESS SIMULATION

**Prepared by:** Zaryab Mustafa  
**Organization:** Internee.pk  
**Task:** Cybersecurity Internship - Phishing Awareness Simulation

## 1. Project Overview

This project demonstrates a controlled, local phishing-awareness simulation using GoPhish and Mailpit.

The purpose was to understand how phishing simulation campaigns work, create a sample awareness email, design an educational landing page, and analyze campaign interactions.

This was a local technical demonstration. No actual Internee.pk employees were targeted, and no external emails were sent.

## 2. Objectives

- Configure GoPhish for phishing simulation.
- Create a sample security-awareness email template.
- Design an educational landing page.
- Configure Mailpit for local email testing.
- Conduct a controlled local campaign.
- Analyze and document campaign results.

## 3. Tools and Technologies Used

1. GoPhish - Phishing simulation and campaign management.
2. Mailpit - Local SMTP email testing and inbox.
3. Web Browser - Accessing the interfaces and training page.
4. Windows PowerShell - Running the local Mailpit server.

## 4. Project Structure

Phishing-Awareness-Assessment/

|__01-GoPhish/
|  |__ GoPhish files, configuration and Mailpit executable

|__ 02_Email_Templates/
|   |__ HTML email template

|__03_Landing_Pages/
|  |__ HTML educational landing page

|__ 04_Campaign_Results/
|__   |__ Campaign exports

|__ 05_Data_Analysis/
|   |__ campaign_analysis.txt

|__06_Screenshots/
|   |__ Project screenshots and evidence

|__ 07_Final_Report/
    |__ Final PDF report

## 5. Implementation

### Email Template
Created an email template named "Security Awareness Simulation 01" containing a security-awareness message and a tracked campaign link.

### Landing Page
Created an educational landing page named "Phishing Awareness Training Page".

It explains common phishing warning signs, including:
- Unexpected or urgent messages.
- Unfamiliar sender addresses.
- Suspicious links and attachments.
- Requests for passwords or personal information.

Password capture and submitted-data capture were disabled.

### Email Testing
Configured Mailpit as a local SMTP testing environment.

It allowed GoPhish to send test messages to a local inbox without delivering emails externally.

### Campaign Configuration
Created a campaign named "Local Phishing Awareness Test 02".

The campaign used:
- Email Template: Security Awareness Simulation 01
- Landing Page: Phishing Awareness Training Page
- Sending Profile: Local Mailpit Testing
- Recipient Group: Local Awareness Test Group
- Dummy Recipient: testuser@example.com

The campaign URL was configured as:

http://127.0.0.1:8080

## 6. Campaign Results

The local campaign produced the following results:

Emails Sent: 1
Emails Opened: 1
Links Clicked: 1
Submitted Data: 0

The campaign email was successfully captured in Mailpit.

The tracking link opened the educational landing page, and GoPhish recorded the interaction.

No personal information or passwords were collected.

## 7. Analysis and Observations

The simulation successfully demonstrated the basic phishing campaign workflow.

The results confirmed:
- Successful local SMTP connection.
- Successful email capture in Mailpit.
- Email-open tracking.
- Link-click tracking.
- Successful opening of the educational landing page.
- No submitted-data events.

These results represent a single-recipient local technical test, not an assessment of employee awareness.

## 8. Limitations

This project was conducted entirely in a local testing environment using a dummy recipient.

No written authorization, internal employee email list, or approved organizational email infrastructure was provided for a real employee campaign.

Therefore, no actual Internee.pk employees were contacted or assessed.

## 9. Recommendations

Before conducting an actual organizational phishing simulation:

1. Obtain written authorization.
2. Use an approved employee email list.
3. Coordinate with the organization's IT and security teams.
4. Use approved email-sending infrastructure.
5. Avoid collecting real passwords or sensitive personal information.
6. Provide security-awareness training based on responsibly collected results.

## 10. Conclusion

This project provided practical experience with GoPhish, Mailpit, email simulation, tracking links, and security-awareness education.

The local demonstration successfully showed how phishing simulation tools can be used to understand phishing techniques and educate users about suspicious emails.

It also highlighted the importance of authorization, safe testing environments, and responsible handling of campaign data.


Prepared by: Zaryab Mustafa
Internee.pk -Cybersecurity Internship Task