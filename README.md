# Everfetch

Cloud browsers for AI agents and data teams.

Every Everfetch session starts from a capture of a real PC. Before it opens, we find where its proxy really exits and
move the device there: timezone, language, date formats, speech voices and the WebRTC address all follow the exit
country. Cookies, localStorage and IndexedDB are saved when the session closes and come back on the next run.

Your code drives the browsers over a REST API. Your agent drives them over MCP (HTTP, API key in a header). Page
control does not use the Chrome DevTools Protocol.

Access is by request for now: [everfetch.com](https://everfetch.com/) or hello@everfetch.com.
