This week I had little time to do a formal LTE but my readings were more oriented towards understanding fundamental concepts and leveraging official documentation. For me, "always go to the source" is a great principle that applies to every single domain of our lives.

So, let's go to the topic and again, keep talking about AI, but this time, more focused in agents, what they are, how they work, and how we can build them. And, since we are leveraging [[Anthropic]] a lot this days, I have embraced their official documentation as my primary source of knowledge.
## AI agents

### Key reading of the week

1. [Building Effective AI Agents \ Anthropic](https://www.anthropic.com/engineering/building-effective-agents) - foundational article that defines what are AI agents (or [[Agentic Systems]]) and the different variations, when to use them, available frameworks, building blocks and patterns to create them and few final recommendations and practices. And, interesting the introduction of the concept of ACI (Agent-computer interfaces) in oposite to the well-known HCI (Human-computer interfaces). Two key types are defined:
	1. **Workflows** - are systems where LLMs and tools are orchestrated through predefined code paths. [This repo](https://platform.claude.com/cookbook/patterns-agents-basic-workflows) shows several example implementations to create LLM workflows.
	2. **Agents** - are systems where LLMs dynamically direct their own processes and tool usage, maintaining control over how they accomplish tasks. [Claude SWE-Bench Performance \ Anthropic](https://www.anthropic.com/engineering/swe-bench-sonnet) is the reference implementation of a real agent for Software Engineering.
### Other

Agents cannot be properly understood without understanding key enabling technologies and concepts:

1. [Introducing the Model Context Protocol \ Anthropic](https://www.anthropic.com/news/model-context-protocol) - this is the original announcement where Anthropic introduced MCP, the simple protocol that "provides a universal, open standard for connecting AI systems with data sources". And this document is great as it guides you through important materials to keep your research and study:
	1. [Model Context Protocol](https://github.com/modelcontextprotocol): open source repo with the specs, docs and SDKs for popular languages, what simplifies (a bit) building our clients or servers. We will talk other day about MCP.
	2. [Download Claude | Claude](https://claude.com/download) is the Claude local desktop app, which was the first one that included an MCP client that supported connection to local MCP servers.
	3. [modelcontextprotocol/servers: Model Context Protocol Servers](https://github.com/modelcontextprotocol/servers) is a repository with a collection of MCP servers and the reference implementation from Anthropic and a list of official integrations. 
	4. [Official MCP Registry](https://registry.modelcontextprotocol.io/) - that's the official registry of the Model Context Protocol servers. It is the official list, but, it does not mean that all MCP servers are official. For example, there are servers to access Bitbucket, but they are community ones, like [MatanYemini/bitbucket-mcp: Bitbucket MCP - A Model Context Protocol (MCP) server for integrating with Bitbucket Cloud and Server APIs](https://github.com/MatanYemini/bitbucket-mcp) or  [lawp09/bitbucket-mcp: MCP server for Bitbucket Cloud API - Pull requests, pipelines, code review tools](https://github.com/lawp09/bitbucket-mcp), all created by the developers community
2. And if you want to play yourself a bit and understanding how it works under the hood, the official documentation has the four key tutorials:
	1. [Connect to local MCP servers - Model Context Protocol](https://modelcontextprotocol.io/docs/develop/connect-local-servers)
	2. [Connect to remote MCP Servers - Model Context Protocol](https://modelcontextprotocol.io/docs/develop/connect-remote-servers)
	3. [Build an MCP server - Model Context Protocol](https://modelcontextprotocol.io/docs/develop/build-server)
	4. [Build an MCP client - Model Context Protocol](https://modelcontextprotocol.io/docs/develop/build-client)
	




