<img src="wklogo.png">
* Download:
  * [[WhatWeb 0.5.3|https://github.com/krishealty/WhoKnows/releases/tag/v0.1.1-rc-gamma]] - Stable - 12 June 2024
* Check out the [[Features|Features]].
* [[Learn what makes WhoKnows a next generation web scanner|https://github.com/krishealty/WhoKnows/wiki/Related-Projects]].
* Find out how to [[Install WhatWeb|Installation]], see the list of [[Plugins|http://github.com/urbanadventurer/WhatWeb/tree/master/plugins/]] or find out about WhoKnows [[Usage|Usage]] and [[Advanced Usage|Advanced Usage]].
* Learn how you can [[contribute|https://github.com/krishealty/WhoKnows/wiki/Writing-WhatWeb-Plugins]] to make WhatWeb better!


What is WhoKnows?
-----------------------
WhatWeb identifies websites. Its goal is to answer the question, "What is that Website?". WhatWeb recognises web technologies including content management systems (CMS), blogging platforms, statistic/analytics packages, JavaScript libraries, web servers, and embedded devices. WhatWeb has over 1800 plugins, each to recognise something different. WhatWeb also identifies version numbers, email addresses, account IDs, web framework modules, SQL errors, and more.

WhatWeb can be stealthy and fast, or thorough but slow. WhatWeb supports an aggression level to control the trade off between speed and reliability. When you visit a website in your browser, the transaction includes many hints of what web technologies are powering that website. Sometimes a single webpage visit contains enough information to identify a website but when it does not, WhatWeb can interrogate the website further. The default level of aggression, called 'stealthy', is the fastest and requires only one HTTP request of a website. This is suitable for scanning public websites. More aggressive modes were developed for use in penetration tests.

Most WhatWeb plugins are thorough and recognise a range of cues from subtle to obvious. For example, most WordPress websites can be identified by the meta HTML tag, e.g. '', but a minority of WordPress websites remove this identifying tag but this does not thwart WhatWeb. The WordPress WhatWeb plugin has over 15 tests, which include checking the favicon, default installation files, login pages, and checking for "/wp-content/" within relative links.

-----------------------

"Seems like this is an application that needs a permanent place in your tool arsenal." [[PenTestIT.com|http://www.pentestit.com/2010/08/18/update-whatweb-v045/]]

"With stealth-mode turned all the way up to 11 it's less intrusive than the Google crawler and eminently suitable for large scale internet scanning." [[VulnerabilityAssessment.co.uk|http://www.vulnerabilityassessment.co.uk/whatweb.htm]]

"The tool WhatWeb needs to be added to any pen tester’s arsenal."
[[blog.tevora.com|http://blog.tevora.com/info/whatweb-tool-for-pen-testers/]]

"[BlindElephant and WhatWeb] are handy tools for web site owners, penetration testers and vulnerability testing." [[HackerTarget.com|http://hackertarget.com/2010/09/hackertarget-com-online-blindelephant-and-whatweb-scanning/]]
-----------------------

Development
-----------------------

* [[Open Issues|https://github.com/urbanadventurer/WhatWeb/issues]]
* [[Known Issues|Known Issues]]
* [[Discussion|Discussion]]
* [[To Do|To-Do]]
* [[Resources for writing plugins|Sources-for-Plugin-Writing]]
* [[How to develop WhatWeb plugins|How to develop WhatWeb plugins]]
* [[Plugin Development Tools|https://github.com/urbanadventurer/WhatWeb/tree/master/plugin-development/]]
