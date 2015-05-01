Another commonly used format string is called the Combined Log Format. It can be used as follows.

`LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-agent}i\"" combined`

`CustomLog log/acces_log combined`

This format is exactly the same as the Common Log Format, with the addition of two more fields. Each of the additional fields uses the percent-directive %{header}i, where header can be any HTTP request header. The access log under this format will look like:

`127.0.0.1 - frank [10/Oct/2000:13:55:36 -0700] "GET /apache_pb.gif HTTP/1.0" 200 2326 "http://www.example.com/start.html" "Mozilla/4.08 [en] (Win98; I ;Nav)"`

The additional fields are:

* `"http://www.example.com/start.html" -> (\"%{Referer}i\")`
    * The "Referer" (sic) HTTP request header. This gives the site that the client reports having been referred from. (This should be the page that links to or includes /apache_pb.gif).
* `"Mozilla/4.08 [en] (Win98; I ;Nav)" -> (\"%{User-agent}i\")`
    * The User-Agent HTTP request header. This is the identifying information that the client browser reports about itself.