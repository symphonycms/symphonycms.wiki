Symphony 2.2 introduced a new email core that allows to use different "gateways" for sending email. Symphony includes two gateways, and more gateways may be installed using extensions. The core gateways are:

* Sendmail

    This is the "traditional" way to send emails, using PHP's `mail()` function and the server's Sendmail socket. Symphony versions prior to 2.2 always used this.

* SMTP

    This allows the system to send emails using a (remote) SMTP server. This method is generally more reliable and can be especially helpful when mail/Sendmail is unavailable (e.g. on localhost, or on cloud setups).


## Setup

An "Email Gateway" section has been added to the `System > Preferences` page, allowing you to define:

* The email gateway you'd like the system to use when it sends email (i.e. when the send-email event option is triggered, or when a password reset has been requested).
* The default sender name and sender address (these are no longer hardcoded in the core and can be changed at any time).
* Gateway-specific settings (visible as soon as you choose a gateway).

_The gateway chosen here only applies to Symphony's native email functionalities. Your own scripts can use any of the available gateways independent of this setting (see next section)._


## Using the Core Email API programatically

From Symphony 2.2, the core email API allows for extra-simple sending of email messages from within your code (e.g. events).

Our first example: We are using all defaults (from Symphony's preferences page), sending plain text only, to only one recipient:

    $email = Email::create();
    $email->setRecipients('foo@example.com');
    $email->setSubject('Symphony email');
    $email->setTextPlain('Hello Alice.');
    $email->send();

And here you see a 'full-blown' email:

    try {
        $email = Email::create('smtp');
        $email->setRecipients(
            array(
                'alice@example.com',
                'Ted Tester' => 'ted@example.com'
            )
        );
        $email->setSubject('Symphony email');
        $email->setTextPlain('Hello Alice.');
        $email->setTextHtml('<html><body><p>Hello Alice.</p></body></html>');

        // Optional: add one or more attachments
        $email->setAttachments(
            array(
                'http://example.com/foo.jpg',
                '/path/to/your/webspace/foo/bar.pdf'
            )
        );

        // Optional: overwrite default sender
        $email->setFrom('ted@example.com', 'Ted Tester');

        // Optional: add 'reply-to'
        $email->setReplyToName('The great Foo Bar');
        $email->setReplyToEmailAddress('reply@example.com');

        // Optional: set a different text encoding (default is 'quoted-printable')
        $email->setTextEncoding('base64');

        // Optional, specific to SMTP: overwrite default connection credentials
        $email->setHost('smtp.example.com');
        $email->setPort('25');
        $email->setUser('foobar');
        $email->setPass('foobarspassword');
        $email->setAuth(true);
        $email->setSecure('tls');  // can be tls, ssl or NULL

        // Optional: add email header fields
        $email->appendHeaderFields(array(
            'X-Tester' => 'Michael E.',
        ));

        $email->send();
    } catch (EmailGatewayException $e) {
        throw new SymphonyErrorPage('Error sending email. ' . $e->getMessage());
    } catch (EmailException $e) {
        throw new SymphonyErrorPage('Error sending email. ' . $e->getMessage());
    }

Please note:

* `Email::create()` will use the default gateway (under preferences). You may as well use a different gateway by specifying the name (as in the gateway class filename):
    * `Email::create('sendmail');`
    * `Email::create('smtp');`
* Many values are **optional** - for some of them, the default values (under "Preferences") will be used if missing.
* `$email->send()` will return true on success.
* Header fields are case-sensitive. They may be overwritten or added using the `appendHeaderFields` method. (Please be careful with this functionality. Wrong header fields may really spoil your emails.)
* Errors (exceptions) will be written to Symphony's log file


### BCC headers

Please never use 'BCC' headers. Email clients might make you think that setting the 'BCC' field will be completely "invisible" to other recipients. But actually email clients never set the a 'BCC' email header; instead they send additional emails to people in the 'BCC' field. This behaviour, however, is not standardized, and your email servers and/or Symphony's email gateways may replicate this or not. So you should never rely on this.

Instead, you may simply send another email with one or more different recipient(s).


### Return-path

RFC 822:

> This field  is  added  by  the  final  transport  system  that
> delivers  the message to its recipient.  The field is intended
> to contain definitive information about the address and  route
> back to the message's originator.

SMTP servers that follow the RFC specification must insert a return-path header (containing the envelope sender address) when the e-mail "leaves the SMTP world".

So while setting a 'Return-path' header might be attempted using

    $email->appendHeaderFields(array('Return-path' => 'bounces@example.com'));

it won't work in most cases, for good reasons.


## Valid email addresses

Email addresses are validated using PHP's native functionality. Generallly, you should keep the following in mind:

* The 'local part' of an email address must use characters <= ASCII 127 (= US-ASCII) according to RFC2822.
* IDN Domain names are not supported.
    * Sendmail: attempts to send, sending breaks w/ "Undelivered Mail Returned to Sender"
    * SMTP: Gateway error: "malformed address: ..."


## Inside the Symphony core

* class.email.php - contains the factory class
* class.emailgateway.php - all email-gateways should extend this class
* class.emailgatewaymanager.php - manager - standardizes the finding and listing of installed gateways
* class.emailhelper.php - a helper class, implements (MIME) encoding methods
* email-gateways folder - contains the core email gateways
    * email.sendmail.php
    * email.smtp.php
