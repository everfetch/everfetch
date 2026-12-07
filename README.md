# Everfetch

Cloud browsers for AI agents and data teams.

Every Everfetch session starts from a capture of a real PC. Before it opens, we find where its proxy really exits and
move the device there: timezone, language, date formats, speech voices and the WebRTC address all follow the exit
country. Cookies, localStorage and IndexedDB are saved when the session closes and come back on the next run.

With access you get the REST API. Planned: an MCP server for AI agents, and Playwright and Puppeteer connections through
an Everfetch endpoint that speaks the Chrome DevTools Protocol while the browser's own debugging port stays closed.

Access is by request: [everfetch.com](https://everfetch.com/) or hello@everfetch.com.
