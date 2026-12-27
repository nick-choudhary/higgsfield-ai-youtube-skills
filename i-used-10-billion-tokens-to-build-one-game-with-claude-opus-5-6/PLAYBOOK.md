# I Used 10 Billion Tokens to Build One Game With Claude Opus 5.6

## Final Result

A playable first-person winter zombie shooter called Tramontane. Built in one day from one prompt. Includes 87 3D models, 25 agents, rented GPUs, and a finished game you can play. Total cost $5,112.

## Skill Installation

Connect Higgsfield MCP to Claude:

1. Open Connectors in Claude at claude.ai/customize/connectors.
2. Add a custom connector. Name it Higgsfield. Paste mcp.higgsfield.ai/mcp.
3. Connect and sign in with your Higgsfield account.

Direct link: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Higgsfield&connectorUrl=https%3A%2F%2Fmcp.higgsfield.ai%2Fmcp

Create a game folder on the desktop with a MODELS subfolder. Download models into it.

## Complete Prompt Library

Initial image prompt:

Make me an image with Nano Banana 3. It’s a winter zombie shooter game, first person, with snow.

Town image prompt:

Make me another one with Nano Banana 3. It’s the main street of a small northern town, about a hundred years ago, and I want a stupid amount of snow. There’s a market, there’s a tram going up the middle, and everybody’s out buying bread. Then the cold hits, and they freeze exactly where they’re standing. There’s a storm coming in, but the windows are still warm. And at the end of the street there’s a hill with a big house on it, with a glowing dome.

Enemy first try:

Make me a monster made of solid ice, with big spikes on his shoulders and glowing eyes. Show me his whole body, on a plain grey background.

Enemy second try (baker):

Make me the baker from that town. He’s a big guy, with a white cap and a long white apron. He froze, so his skin’s blue and his eyes glow a little. But he still has a normal human face, and he looks tired. Show me all of him, facing the camera, with his arms away from his body, and nothing behind him.

Bakery image:

Now make me the bakery he works in, with Nano Banana 3. It’s a narrow brick house from about a hundred years ago, three floors, with a dark green shop front and bread in the window. Show me the whole building from the front corner, with nothing around it.

3D model conversion:

Turn the baker into a 3D model with Tripo H3.1, on the highest quality settings.

Game brief:

So that’s my game. Write it up as one page that a game developer could build from. I’ve only thought about the fun parts, so you work out the details. Just make sure somebody could check every line by playing it. And if something’s really my call, leave it open and tell me. Then save it in the game folder.

Folder setup:

Make a folder for this game on my desktop, with a folder called MODELS inside it. Download the baker, call the file “baker,” and put him in there. Do the same with every model we make after this.

## Step-by-Step Recreation Playbook

Answer five questions first:

- Where am I? A real town about a hundred years ago, buried in snow. No army base.
- What’s coming at me? Townspeople. Some froze and never move again, and you never shoot them. Some got back up.
- What do I do about it? A three-barrel shotgun that throws me backwards when I fire all three, and a really big hammer. Leave the third weapon open.
- Who am I? The last person off the train. Nobody explains anything.
- Where does it end? In the house on the hill. Whatever glows in there is waking them up, so get in and break it.

Generate images with Nano Banana 3. Convert the baker and other assets to 3D models with Tripo H3.1 on highest quality. Keep arms away from body, full body visible, plain background.

Generate 82 models for the town: 17 running people, 30 frozen people, 35 houses. Generate five one-offs separately: shotgun, hammer, mansion, bugle, side of beef.

Write the one-page brief. Split the game into jobs for agents. Paint the finished game first. Aim for something playable in four hours. Use a judge agent to test and report issues.

Rent GPUs (RTX PRO 6000, up to eight at once, 98 credits per hour each). Claude sets up Unreal Engine and Blender on the machines. Use Claude Opus 5.6 in auto mode. Provide the game page, workflow page, and MODELS folder. Set a 12-hour limit.

Build your own version by answering the five questions, making one of everything and checking it, putting details on a checkable page, painting the finished game first, playing early, and getting someone else to judge it.

## Key Learnings & Replication Notes

One lazy prompt plus structured questions produces a full brief. Check every model before bulk generation. Play early even if ugly. A judge agent catches breaks. Costs add up fast: GPUs, assets, and Claude tokens.

## Raw Links

- Video: https://www.youtube.com/watch?v=ZxOz0cq-Lz4
- All Prompts: https://higgsfield.ai/ab/rmxjfy
- Connect Higgsfield to Claude: https://higgsfield.ai/ab/ixadev
- Christmas Sale: https://higgsfield.ai/ab/ogbupi
- Higgsfield MCP: https://higgsfield.ai/mcp
