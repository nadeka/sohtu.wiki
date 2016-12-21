# Solution Description

Application provides tools for automated email marketing. It allows you to import mailing list with contacts, creating an email with custom content and schedule when to send the campaign.

## How to send an email campaign:

1. Navigate to Marketing > Create New Campaign

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/step1.PNG)

2. Fill in the campaign name and subject of the email. (Invalid or missing content in the fields will result in warning alerts under the fields and in the “Confirmation” -page. The only requirement for the name and subject is that they must be over 2 characters long) You can navigate through the process via the breadcrumbs and/or the green buttons labeled “Next” and “Previous”.

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/step2.PNG)

3. By clicking on the “Choose” -button under “Mailing lists” you open the below window. Here you can choose any of the existing mailing lists. The emails contained in these mailing lists will be the emails receiving your email campaign.

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/step3.PNG)

4. By clicking “Import” in the above window the below window will be shown. Here you can import an existing mailing list from your computer. For now the only supported format is .csv.

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/step4.PNG)

 Contacts will be created from the contacts in the imported csv file. Contacts are saved in the database. The “Reset” -   button resets the information on the page, emptying all the input-fields.
 Before importing a list, it must be named (same name can’t be given to different lists).

5. Next part is choosing the template for your campaign. The user is shown thumbnails of the existing templates in the database. Templates are created using html, mainly with html tables. Before a template is chosen, the user can’t access “content” page for modifying the content of the template. Once a template it chosen, disabled (grey) “Next”-button will turn green and can be used for navigation.

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/step5.PNG)

6. Choosing another template after modifying content will revert all the changes that have been made to the content: If you choose a template, navigate to another point of the process and come back to click on a new template you are prompted with the following message.

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/step6.PNG)

7. On the content page you can edit the content of your campaign. In this template the header is in the red box. You can only edit the text of the header, but not its color, font or style. This is achieved by the following html:

`<h1 style="background-color: #ffb3b3; padding: 1em; text-align: center;">
    <div contenteditable="true">
        Your header here!
    </div>
</h1>
`

We set contenteditable to true, which allows the user to edit the text. Another important part is the text-align: center, this sets the header always in the center in every device that is viewing the email. 

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/step7.PNG)

The main contents of the email is modified using TinyMCE plugin. The user can use bold, italics, align the text and add links by clicking on the “chain/link” icon. To add modifiable paragraph to a template, paragraph is put inside a div class “editable”. 

`<div class=”editable”>
	<p>Check out our awesome christmas deals!</p>
</div>
`

8. On the schedule page the user can choose when the campaign will be sent. The first thing you can choose is the time. From the calendar you can choose the date. By clicking “Set current time” the email will be sent right away when you have confirmed the campaign in the last part of the process. 

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/step8.PNG)

 The user can also choose to send a test email if the user wants to see how the email looks like when sent. This  functionality does not work yet!

 The campaign is sent to the backend, where it will be sent to SendGrid one day before the scheduled time (if the scheduled time is greater than 1 day).

9. On the confirmation page the user will see the ready email and all the information about the campaign. By clicking “Confirm” -button the campaign will be sent. If something has not been filled the user will be informed with an alert message. “Confirm” -button is disabled until all the required fields are filled.

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/step9.PNG)

10. After clicking “Confirm” -button, the user will be redirected to the marketing-overview page with a success message.

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/step10.PNG)

## Technical specifications

### Frontend

Angular2
Bootstrap
ng2-bootstrap

Components used for creating email campaigns:
campaign-breadcrumb.component
campaign-confirmation.component
campaign-content.component
campaign-chosen-template.component
campaign-schedule.component
date-time-picker.component
test-email.component
campaign-settings.component
campaign-basic-info.component
campaign-mailing-lists.component
campaign-templates.component
campaign-templates-list.component	

Components used for mailing lists:
mailing-lists.component
import-mailing-lists.component

All of the html-template and css-style content is in external files  and not inside the components. Html-templates are named like their respective component files (e.g. campaign-breadcrumb.component  has campaign-breadcrumb.template.html  and campaign-breadcrumb.style.css  files in the same folder that contain html and css for the component).

Services in .src/app/services:
  alerts.service: Set alerts, get alerts and remove alerts to be used between pages 
  campaign-creation.service: Used to set and get all the properties of a campaign. Also contains the methods for   communicating with the backend (POST campaign and test campaign)
  contacts.service: Creates contacts and contains method for posting them to the backend
  file2json.service: Csv file to json
  html2image.service: Creates the thumbnails for the templates on the choose template page (Not in use at the moment)
  mailing-lists.service: GET and POST -methods for getting/posting mailing lists from/to the backend
  templates.service: GET -method for getting templates from the backend 
  language.service: Contains configuration for english words. Language can be set in the settings.ts file

Models in .src/app/models:
  campaign.model
  campaign-mailing-list.model
  campaign-template.model
  contact.model
  mailing-list.model
  modified-template.model
  template.model

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/component_diagram.png)

### Backend

We use Node.js and the Hapi.js framework in the server. The database queries are made with knex.js and bookshelf.js. The backend running in Amazon Elastic Beanstalk connects to a PostgreSQL database running in the Amazon RDS.

Currently, the following requests are supported:

-POST /email-campaigns

Parameters:
content: The email as html
mailingLists: The id’s of the selected mailing lists as an array
name: Email campaign name
schedule: The scheduled date for the campaign
status: Status of the campaign
subject: The subject to be used in the email
template: Id of the used template

Example request:

`{`
`"content":"<h1>10% Off</h1>",`
`"mailingLists":[1],`
`"name": "Winter2016SeasonSale",`
`"schedule":"2016-12-06T22:10:54.155Z",`
`"status":"pending",`
`"subject":"10% Off Selected Items",`
`"template":"1"`
`}`

Example response:

`{`
  `"id": 19,`
  `"templateId": 1,`
  `"name": "Winter2016SeasonSale",`
  `"subject": "10% Off Selected Items",`
  `"content": "<h1>10% Off</h1>",`
  `"schedule": "2016-12-06T22:10:54.155Z",`
  `"createdAt": "2016-12-16T11:33:26.160Z",`
  `"updatedAt": "2016-12-16T11:33:26.160Z",`
  `"status": "pending",`
  `"mailingLists": [`
	`{`
  	`"id": 1,`
  	`"name": "List 1",`
  	`"description": "Description 1",`
  	`"createdAt": "2016-12-16T08:21:54.328Z",`
  	`"updatedAt": "2016-12-16T08:21:54.328Z",`
  	`"members": [`
    	`{`
      	`"id": 1,`
      	`"firstName": "Salli",`
      	`"lastName": "Saarenpää",`
      	`"email": "salli.saarenpää@gmail.com",`
      	`"telephone": "0400 123 456",`
      	`"gender": "Female",`
      	`"createdAt": "2016-12-16T08:21:54.300Z",`
      	`"updatedAt": "2016-12-16T08:21:54.300Z"`
    	`},`
    	`{`
      	`"id": 2,`
      	`"firstName": "Pekka",`
      	`"lastName": "Pouta",`
      	`"email": "pekka.pouta@hotmail.com",`
      	`"telephone": "050 5433 343",`
      	`"gender": "Male",`
      	`"createdAt": "2016-12-16T08:21:54.309Z",`
      	`"updatedAt": "2016-12-16T08:21:54.309Z"`
    	`}`
  	`]`
	`}`
  `]`
`}`

-POST /mailing-lists

Example request:

Example response:

-GET /mailing-lists

Example response:


## SendGrid

Because Sendgrid only accepts emails up to 72 hours in advance, the email-campaigns are first kept in the database in a ‘pending’ state. Once a day, the server performs a query that fetches all email-campaigns that should be sent in the next 24 hours and sends them to Sendgrid. The timing of this action can be changed by editing the cron in config/schedule.js. The hours constant in the same file defines how many hours earlier the email campaigns are sent to Sendgrid. This should not be more than 72. 

Because the backend currently allows sending campaigns immediately, all upcoming campaigns need to be checked and possibly sent immediately. This is done in the createEmailCampaign -method in the email campaign controller.

Canceling scheduled campaigns has not been implemented. To cancel a campaign that has not yet been sent to Sendgrid, the email campaign status should be set to something other than ‘pending’. Canceling campaigns that have already been sent to Sendgrid requires adding a batch id to the requests and using that to cancel the campaign. Currently, no batch id is used nor stored.

Currently the backend in Elastic Beanstalk is using our team’s free Sendgrid credentials. To change this, you need to update the environment variable SENDGRID_API_KEY in Elastic Beanstalk.

The sender of the emails is currently stored in the environment variable SENDER.

Because Sendgrid only stores the activities, such as clicks and opens for 7 days, these would need to be stored into the database using Sendgrid’s Event webhooks.


# Setup for developement

## Frontend:

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/frontend_deployment.PNG)

## Backend:

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/backend_deployment.PNG)

# Maintenance & Operations Guide

## Architecture diagram

![](https://github.com/nadeka/sohtu/blob/develop/documentation%20pictures/architecture_diagram.PNG)

### Known bugs

You can navigate between the pages using the address bar, even though the navigation buttons won't allow it, thus breaking the process and pages.
The email on the confirmation page can be modified
