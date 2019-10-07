This section shows you how to create Text Filters.

These Text Filters are applied to Tickets and to Followups at creation and at update time.

They are based on PHP regular expressions (regexp). The regexp filters can be case insensitive and and must be unicode.

Ticket Cleaner Plugin internal mechanism is based on preg_replace() PHP function (refer to PHP online help for more details)

Text Filter Types There are several different types of Text filters:

1. Filter type = 'Description', for ticket content (i.e.: ticket description)
1. Filter type = 'Title', for ticket titles

It's possible to have several different filters for each type, filters are ordered (with the order number) to define priority inside a type.

It's possible to define if a filter is active or not.

It's advised to set a name and comments for each filter.

Note: most of the time you'll need to test your regex. For this I advise you to use an online regex tester like https://regex101.com/#pcre, See [[Debug filters]].

Let's see an example of filter now:

## Example of signature

You have the following kind of signature:

[[images/signature example.png]]

And you want to filter out the text from `the company` to `prohibited.`

Depending on the type of Ticket Description you have: Text or rich text for helpdesk: the filters will not be the same.

filter for text:

[[images/Ticket Cleaner - Filters - Main TXT2.png]]

filter for HTML (rich text):

[[images/Ticket Cleaner - Filters - Main HTML.png]]

You may also use this type to define what replacements should be made inside Tickets and Followups descriptions.

## Example: you want to replace three (or more) empty lines by only two...

    regexp: `/(\\r\\n){3,}/ui`

    replacement: `\r\n\r\n`

The order is used to define order of replacements

Example: first replace three (or more) empty lines by two empty lines, and then replace multiple whitespaces (more than two) by only one space.
