The [training request form](https://docs.google.com/forms/d/1tjzQ1hqVlRfCiz9zQSYw0p2gryp9A0MSx1cxjO3Z0To/edit) is hosted and managed through a GSA Google Form. It stores it's submissions in an underlying GSA [Google Form](https://docs.google.com/spreadsheets/d/1SljEuXOsP8iCESoksHgvZsHBgIN0wqUyivZPHnhs7Wo/edit#gid=196010832) as well. The form and spreadsheet are owned by DigitalGov, so for editing/admin changes please coordinator with DigitalGov.

Additionally, the default behavior of Google Forms is to email a notification to collaborators when someone submits the form, however the notification email only contains a link to view the submitted content - the content is not shown in the notification email itself. This is problematic for folks that may have Google Apps blocked. In order to have the contents emailed directly to an email or distribution list an additional Google Script is connected to the Google Sheet. For reference, here is the content of the Google Script:

```
function sendFormByEmail(e) {    
  var email = "ENTER EMAIL ADDRESS HERE"; 
  var subject = "New Training Request";  
  var s = SpreadsheetApp.getActiveSheet();
  var headers = s.getRange(1,1,1,s.getLastColumn()).getValues()[0];    
  var message = "";    

  for(var i in headers)
    message += headers[i] + ' = '+ e.namedValues[headers[i]].toString() + "\n\n"; 

  MailApp.sendEmail(email, subject, message); 
}
```