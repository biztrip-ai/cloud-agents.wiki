Here is a description of my ideal cloud agent orchestration system:

1. The orchestration is "MCP enabled" so that I can drive the agent setup via a master agent (running either locally or remotely).
2. The instructions setup of my agents is declarative through a web UI. I want to define each agent by name and give it a specific  role  and instructions.
3. "System credentials" are managed centrally via the admin. I am able to configure any Agent to use any given credential. And "renew the oauth" flow is handled gracefully.
4. System credentials are available to remote agents that connect to the orchestration system (either directly or via a local proxy so credentials are hidden).
5. Agents can be "powered" by any selection of harness or model. If I use a frontier model can I use subscriptions to power it.
6. I can run my agents in the cloud, and each gets a full persistent development environment including web browser. Setup is automatic so that agents tie back to the control plane and I can modify them either through the Admin or via my own agent through the control plane MCP.
7. The orchestration system includes a Task Manager, which can manage issues across multiple projects. This could be a frontend on JIRA, or it could be native.
8. The Task Manager has a Kanban view, using cards, where most items are described visually. If I start with a language description of some feature, the PM or Design agent should attach a design to the card before it gets built.
9. The task system should be reachable by MCP.
10. I should be able to configure agents to listen to and modify ticket states.
11. Agents should connect to my messaging system where I can talk to them. But their sessions should be visible on the admin system also.
12. Admin view shows the token usage and cost of each agent.

