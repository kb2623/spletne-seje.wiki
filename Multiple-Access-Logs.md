Multiple access logs can be created simply by specifying multiple [CustomLog](https://httpd.apache.org/docs/2.2/mod/mod_log_config.html#customlog) directives in the configuration file. For example, the following directives will create three access logs. The first contains the basic CLF information, while the second and third contain referer and browser information. The last two [CustomLog](https://httpd.apache.org/docs/2.2/mod/mod_log_config.html#customlog) lines show how to mimic the effects of the ReferLog and AgentLog directives.
```
LogFormat "%h %l %u %t \"%r\" %>s %b" common
CustomLog logs/access_log common
CustomLog logs/referer_log "%{Referer}i -> %U"
CustomLog logs/agent_log "%{User-agent}i"
```
