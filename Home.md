## Hi there! <br/>
Welcome to the  Mail_Sender Project
We're delighted to introduce you to Mail_Sender, a Django Rest Framework project that simplifies the process of sending emails. With Mail_Sender, you can effortlessly send emails without the need for authentication, making it a hassle-free experience for your email communication needs.


***
---

# Project Documentation: Mail_Sender API

## 1. What is Email?

Email, short for electronic mail, is a method of exchanging digital messages over the internet. It involves the transmission of messages containing text, files, or attachments from one user to another using email addresses. Email has become a ubiquitous form of communication, widely used for personal, professional, and business purposes.

![Loading picture](https://github.com/mdshahadothosen2001/repo.db/blob/main/db/Mail_Sender/sending-email.PNG)

## 2. How to Send Email?

Using send_mail from Django's django.core.mail module is a straightforward way to send emails in a Django project. 

Make API which allows you to send emails effortlessly without the need for an email address or login credentials. To send an email, you can make a simple HTTP POST request to the API endpoint. Send email to any email address as Json form request data used this API. And also can use UI based sending form Live at `yourmailsender.vercel.app`. 

![Loading picture](https://uit.stanford.edu/sites/default/files/styles/newsletter_photo/public/bulkemail.png?itok=2SruiihH)

#### Request Method: POST

#### Request Payload:
- `email`: The recipient's email address.
- `subject`: The subject of the email.
- `body`: The content or body of the email.

#### Example Request (Using Json):
```bash
  https://pmshosen.pythonanywhere.com/send/mail/
```

```bash
{
  "email": "example@example.com",
  "subject": "example",
  "body": "Hello receiver"
}
```

#### Response:
Upon successful execution, the API will return a response indicating that `Successfully send your message to this mail address!`.

## 3. Why Use Email?

### Importance of Email Communication

- **Universal Reach**: Email is widely accessible, making it an effective means of communication globally.
- **Formal Communication**: Email is commonly used for formal and professional communication.
- **Documentation**: Emails provide a written record of communication, useful for reference and documentation.
- **Attachment Support**: Emails can include attachments, enabling the sharing of files and documents.

## 4. About Mail_Sender Project

Mail_Sender is a Django Rest Framework project designed to simplify the process of sending emails. It eliminates the need for user authentication, making it convenient for quick and hassle-free email sending.

### Features
- **No Login Required**: Users can send emails without the need for authentication.
- **Simplified API**: Easy-to-use API endpoint for sending emails programmatically.
- **Quick Integration**: Mail_Sender can be seamlessly integrated into various applications and services.

## 5. How to Access Mail_Sender

### API Endpoint: `pmshosen.pythonanywhere.com/send/mail/`

To send emails programmatically, use the API endpoint: `pmshosen.pythonanywhere.com/send/mail/`. Make sure to include the required parameters ( `email`, `subject`, and `body`) in your POST request.

### UI Access: Live at `yourmailsender.vercel.app`

For those who prefer a graphical user interface, Mail_Sender is also accessible via `yourmailsender.vercel.app`. Visit the website to send emails interactively without the need for any coding.

![Loading picture](https://github.com/mdshahadothosen2001/repo.db/blob/main/db/Mail_Sender/UI.PNG)

---

Thank you <br/>
Md. Shahadot Hosen
---
---
---