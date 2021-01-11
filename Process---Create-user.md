A user is created in three steps 
1. Create account with login.status = **MAIL_CONFIRMATION_TO_SEND** and users.emailConfirmed = false
1. A scheduled job select all the logins with previous status and send a mail to confirm email/account. If mail is sent, login.status = **WAIT_ACCOUNT_CONFIRMATION** and in case of error login.status = **MAIL_CONFIRMATION_TO_SEND_ERROR**
1. User follow the link in email confirmation account. So login.status = **ACTIVE** and users.emailConfirmed = true; 
