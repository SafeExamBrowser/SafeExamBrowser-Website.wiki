**URLFilterRules** Array of dictionaries each containing a set of URL filter rules. URL filtering is enabled/disabled with the keys _URLFilterEnable_ and _URLFilterEnableContentFilter_. 

  

Keys in the _URLFilterRules_ array dictionaries:

- **action** Integer with a value representing one of the _URLFilterRuleActions_. The URL filter processes first the expressions of block actions and then one by one. If the URL doesn’t match one expression, then the next expression is processed. The actions described below are used to decide what to do if the URL matches the expression.  
  

Possible actions:
    - **block **If the URL matches the expression, then it is rejected and processing of following actions inside this rule and processing of rules following the current one is stopped.
    - **allow **If the URL matches the expression, then it is accepted and processing of following actions inside this rule and processing of rules following the current one is stopped.

If the URL filter reaches the end of the last allow rule (means there was no matching _block_ or _allow_ expression found), then the URL is discarded. If you want the URL to be accepted if no matching _block_ (or _allow_) expression was found, then add an &lt;_allow *&gt;_ action/expression.

Possible values for the _action_ key (in the user interface only the actual action name is shown, see above):

enum {

    URLFilterActionBlock                        = 0,

    URLFilterActionAllow                        = 1

};

typedefNSUInteger URLFilterRuleActions;

- **active **Boolean indicating if the action is active.  

- **expression **String containing the filtering expression or pattern, either in the regular expression format (_regex_ = _true_) or (_regex_ = _false_) a simpler filter expression containing the wildcard char &lt;*&gt;. A filter expression can filter against all elements of a URL/URI according to [RFC 3986](http://tools.ietf.org/html/rfc3986%23section-3.4):  
  
scheme://user:password@host:port/path?query_string#fragment_id  
  
Format for a filter expression in the non-regex format:
- Scheme is optional, and must be followed by '://'.
- The host field is required (besides when filtering against a protocol like about:blank or data:), and is either a partial or full hostname or an IP address. It can also contain or be replaced completely with the wildcard '*' char, see below for details. The URL filter doesn't resolve hostnames itself, so if you allow everything and only block 'hostname.com', then that host could still be reached using its IP address. You should therefore mainly use whitelisting to allow accessing only specific sites during an exam.
- An optional '.' (dot) can prefix the host field to disable subdomain matching, see below for details.
- An optional port can come after the host and always has to start with the character ':'. It must be a valid port value from 1 to 65535.
- An optional path can come after the host or after the port and always has to start with the character '/'. Parts of the path can be replaced with the wildcard char '*'.
- URL parameters like a query string can be indicated and always have to start with the character '?'. Parts of the query can be replaced with the wildcard char '*'.
- Filtering against a fragment usually doesn't make sense, as the content can be reached by scrolling the loaded page. Allowing specific fragments could force people to use a link to a particular anchor on a page (other links would not work).

- Examples for filter expressions:
- &lt;example.com&gt; matches &lt;example.com&gt;, &lt;www.example.com&gt; and &lt;www.mail.example.com&gt; (internally processed as a host name search for example.com and a search for *.example.com)
- &lt;.www.example.com&gt; matches exactly &lt;*://www.example.com&gt; (no other subdomains)
- &lt;mail.*&gt; matches all hosts having a subdomain or domain 'mail', like  &lt;mail.ethz.ch&gt;, &lt;www.mail.gov.to&gt;, &lt;mail.com&gt;
- &lt;*:8088&gt; matches all requests to port 8088
- &lt;example.com/stuff/*&gt; matches all requests to any subdomain of &lt;example.com&gt; that have &lt;stuff&gt; as the first segment of the path
- &lt;example.com/images/*.png&gt; matches all requests to any subdomain of &lt;example.com&gt; that have &lt;/images/&gt; as the first segment of the path and &lt;.png&gt; as the path extension of an file URL (means it matches all PNG images in the &lt;/images&gt; directory or its subdirectories)
- &lt;*.net&gt; matches all host with any kind of subdomains in the .net top level domain like &lt;example.net&gt;, &lt;www.example.net&gt;, &lt;www.mail.example.net&gt;
- &lt;*/*.net&gt; matches all files with a &lt;.net&gt; file extension on any host

  

You should consider using a regular expression if performing complex filtering (when a simple filter doesn't cover all possible cases how that complex URL could be formatted) or split the expression into several filter rules. The order of filter rules is not relevant.

 

- **regex **Boolean indicating if the action rule is a regular expression. If _regex_ is set to _false_, then the rule is formatted using the wildcard * (stands for an arbitrary string of any length).