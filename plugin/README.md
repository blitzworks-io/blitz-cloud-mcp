# blitz.cloud plugin for Claude Code

Host apps on blitz.cloud from Claude Code: install one of the App Store apps, deploy a Docker image or a GitHub repository, upload your own code, and read logs and databases. Servers are in the EU.

The plugin connects Claude Code to the blitz.cloud MCP server ([mcp.blitz.cloud](https://mcp.blitz.cloud/mcp)) and adds five skills:

- `deploy-to-blitz-cloud` walks Claude through a first deploy from the App Store, a Docker image, GitHub or code without GitHub.
- `deploy-github-repo-to-blitz` puts a GitHub repository online with its settings, a database and a live address, and reads the build doctor when a build fails.
- `migrate-from-heroku-to-blitz`, `migrate-from-render-to-blitz` and `migrate-from-vercel-to-blitz` move an app from those hosts and say up front what does not carry over.

Heroku, Render and Vercel are trademarks of their owners. These skills are not made or endorsed by them.

## Install

Add it from the plugin menu in Claude Code. The [repository page](https://github.com/blitzworks-io/blitz-cloud-mcp) shows the other ways.

The first time Claude uses a blitz.cloud tool, your browser opens and you sign in to blitz.cloud. Nothing else to set up.

## Links

- [Guide](https://blitz.cloud/docs/ai-assistants/)
- [Privacy](https://blitz.cloud/privacy/)
- [Source and other clients](https://github.com/blitzworks-io/blitz-cloud-mcp)
