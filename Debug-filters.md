## How to debug (test) filters?

The plugin implements a debug feature that permits to trace filter actions on ticket content.

To activate this mode, you have to switch GLPI into 'Debug mode' (only 'super-admin' can do that).
Beware that the GLPI debug mode is only active for super-admin users, and of course it is not active with the cron...   
If you are you trying to integrate emails, then, you may run the mailgate manually from the 'automatic actions', and such the debug mode will be active (if enable in your super-admin profile).
    
And the result of this is that each time a filter is applied it will trace into the 'TicketCleaner.log' file (which is in glpi `/files/_log/` folder) the result of the filters.

## Example:

if you want to filter an email signature which looks like:

> **Someone Someone**

> GLPI Development

> company (“the Company”) 
 

> _No employee or agent of the Company is authorized to enter into any legally binding Agreement by e-mail or by any other electronic means unless that Agreement is expressly confirmed as part of a final contract issued in writing by an authorized Representative of the Company. is used as a trademark. In any cases the Company’s General Terms and Conditions and any other documents referred in the Company’s offer shall exclusively apply to business relationships. This message and any attachments are confidential, for the exclusive use of the addressee and may be legally privileged. Any other distribution, use or reproduction is unauthorized and prohibited._

The filter regex will be: `/[a-z ]+\(“the Company”\).*?prohibited\./ui`

Then you may get in the TicketCleaner.log file something like:

> 2016-06-07 11:33:00 [2@FRY07689]
> <br>	Initial text content: \<p>blablablabla\</p>\r\n\<p> \</p>\r\n\<p>blablabla\</p>\r\n\<p> \</p>\r\n\<p>\<strong>someone someone \</strong>\<br />GLPI Development\</p>\r\n\<p>company (“the Company”) \<br /> \</p>\r\n\<p>\<em>No employee or agent of the Company is authorized to enter into any legally binding Agreement by e-mail or by any other electronic means unless that Agreement is expressly confirmed as part of a final contract issued in writing by an authorized Representative of the Company. is used as a trademark. In any cases the Company’s General Terms and Conditions and any other documents referred in the Company’s offer shall exclusively apply to business relationships. This message and any attachments are confidential, for the exclusive use of the addressee and may be legally privileged. Any other distribution, use or reproduction is unauthorized and prohibited.\</em>\</p>\r\n\<p> \</p>

> 2016-06-07 11:33:00 [2@FRY07689]
> <br>	After filter: Main TXT	 text: \<p>blablablabla\</p>\r\n\<p> \</p>\r\n\<p>blablabla\</p>\r\n\<p> \</p>\r\n\<p>\<strong>someone someone\</strong>\<br />GLPI Development\</p>\r\n\<p>\</em>\</p>\r\n\<p> \</p>

You may use the 'initial text content' or the 'After filter XXX text and copy/paste it to https://regex101.com/#pcre in order to test your regex. Where XXX is the name of the applied filter.


