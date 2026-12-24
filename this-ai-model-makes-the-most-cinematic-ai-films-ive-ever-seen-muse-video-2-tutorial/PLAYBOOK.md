# This AI Model Makes The Most Cinematic AI Films I've Ever Seen (Muse Video 2 Tutorial)

## Final Result
Dark Butterfly: a 4-minute-37-second trailer for a fictional 1997 Tokyo neon-noir film. Made in 10 hours total (4 hours generation, 6 hours post). 191 generations across 23 story parts, three takes each, plus B-roll. One person directed. Claude (via Higgsfield MCP) wrote every prompt, ran generations, and prepared the edit. No hand-typed prompts. The result looks like one film because one Markdown file described the entire look, camera, acting, and rules.

## Skill Installation
No downloadable .skill file. The workflow runs through the Higgsfield MCP connector.

For Claude:
1. Go to claude.ai/plugins.
2. Add a custom connector. Name it Higgsfield. Paste mcp.higgsfield.ai/mcp.
3. Click Add, then Connect and sign in.

For ChatGPT:
1. Open Plugins at chatgpt.com/plugins.
2. Search for Higgsfield and click Add.
3. Sign in.
4. Mention @Higgsfield in any chat to generate.

Use a top-tier model (Claude Opus/Fable or Astra). Smaller models drop rules across long documents.

## Complete Prompt Library

### Reference-to-Rules Prompt (for Gemini or Higgsfield Supercomputer)
Look at these reference images. Describe what they share as rules I can give to a video model.

Cover: where the light comes from, where the camera stands, what the lens does to a face, the colours, and the film grain.

Write rules, not impressions.

### Dark Butterfly Style Guide (example MD file)
# Dark Butterfly: film rules

## Vision
Tokyo, 1997, almost always at night.
A plain girl from the countryside becomes a star model, is framed, and chooses revenge.

## Style
- Light: practical light only. Name every lamp in the scene. No extra light from the camera side.
- Shadow side: light behind the person, camera on the dark side of the face.
- Colour: green, red and black, with amber for warmth.
  70% shadow with one wash of colour, 25% skin and warm lamps, 5% one hot accent.
- Lens: 9.8mm ultra-wide, a hand's width from the face.
- Film: fast tungsten stock pushed two stops, coarse grain, soft halation around lights.

## Camera and acting
- Camera: handheld, restless, slightly tilted off level.
- Acting: feeling shows in the body. Breath, hands, jaw. No grimaces.
- For every scene, write the cause of the feeling and how the character hides it.

## Never
- No mobile phones or flat screens. It is 1997.
- No readable text or subtitles in the frame.
- Nobody looks into the lens.

### Opening Phone Booth Scene Prompt (multi-shot, with references)
A multi-shot sequence from a 1997 Tokyo night film, the opening of its trailer: a poor girl from the countryside calmly calls her mother from a street phone booth.

Light: only the practical light that is really there: the single cold white-green fluorescent tube in the booth ceiling, red and pink neon from the street smeared by rain on the glass, one orange sodium street lamp; no soft beauty light.

Every shot is filmed from the shadow side: the camera always stands on the dark side of each face, and the light comes from behind and across the person, so the cheek nearest the lens falls into shadow and only the far cheek, the bridge of the nose and the rim of the eye catch the light; never a flat front-lit face.

Lens and camera: a 9.8mm ultra-wide lens held a hand's width from faces; handheld, restless, slightly tilted off level. Film: fast tungsten stock pushed two stops, coarse grain, soft halation around every light.

Acting: raw, unperformed naturalism. The cause of her feeling: she is alone and almost broke in Tokyo, and her mother must not worry. How she hides it: a calm, bright voice and a small smile for the phone, while her free hand clutches her last coins. Feelings come out of the body: breath, swallowing, hands, jaw.

The heroine is the woman in @Image 1: take her face, hair and body, never her clothes. Thick round glasses, uneven bangs, no make-up; a faded denim jacket over a grey sweater.

The place is a street telephone booth like @Image 2. Use @Image 2 only for the booth's materials, colours and light.

Shot 1, 0-2 s. Still macro: her open palm holding three worn coins on a crumpled train ticket, green light falling from beyond her hand.

Shot 2, 2-7 s. Inside the booth, close, from her shadow side: her face fills the left of the frame. She holds the receiver with both hands and says calmly, making her voice brighter than she feels: 「お母さん、私は大丈夫。…仕事も、すぐ見つかるから。」 The smile does not reach her eyes; she swallows.

Rules. No music, only live sound: rain on the booth roof, the fluorescent hum, her breathing. Every line is spoken on screen, lips moving. No subtitles and no readable text. Nobody looks into the lens. Tokyo, 1997: no mobile phones, no flat screens.

### Agency Casting Scene Prompt
A multi-shot sequence from a 1997 Tokyo night film: the owner of a model agency looks the heroine over and tells her she is ordinary.

Light: only the practical light that is really there: a cold green fluorescent tube over the desk, red neon from the street through the window behind her; no soft beauty light.

Every shot is filmed from the shadow side: the camera stands on the dark side of each face, and the light comes from behind and across the person; never a flat front-lit face.

Lens and camera: a 9.8mm ultra-wide lens a hand's width from faces; handheld, restless, slightly tilted off level. Film: fast tungsten stock pushed two stops, coarse grain, soft halation around every light.

Acting: raw, unperformed naturalism. The cause of her feeling: she has seen a hundred girls like this one today. How she hides it: a polite, bored half-smile. Feelings come out of the body: smoke, a slow blink, the hand with the cigarette.

The agency owner is the woman in @Image 1: take her face, hair and body, never her clothes. A silver bob, dark red lipstick, a black high-neck sweater.

Shot 1, 0-5 s. Close, from her shadow side: she draws on the cigarette and studies the girl off screen; smoke drifts through the green light. Her eyes stay on the girl.

Shot 2, 5-10 s. She points at the girl with the cigarette and says flatly: 「あなたは普通よ。」 She holds the girl's eyes while she speaks and after.

Rules. No music, only live sound: the fluorescent hum, traffic outside, the cigarette paper burning. Every line is spoken on screen, lips moving. No subtitles and no readable text. Nobody looks into the lens.

### Generic Prompt (what fails)
A cinematic shot of a young woman calling her mother from a phone booth in Tokyo at night, 1990s, moody neon lighting, film grain, emotional.

## Step-by-Step Recreation Playbook
1. Write the idea in four sentences: place, year, main character, the turn in her story. Example: Tokyo 1997. Plain countryside girl told she is ordinary. Surgeon changes her face. She becomes a star, is framed, chooses revenge. Make it a trailer.
2. Gather visual references that match the feeling (late-90s Tokyo night cinema).
3. Feed references to Gemini or Higgsfield Supercomputer with the reference-to-rules prompt. Correct the output. Save as one MD file covering vision, style, camera, acting, and a Never list. Name every practical light source. Specify exact lens distance and shadow-side camera rule. Repeat the same rules in every later prompt.
4. Connect the agent (Claude or ChatGPT Astra) to Higgsfield MCP.
5. Give the agent the MD file. Have it generate character cards and location stills in Soul Cinema (casting-card style: portrait + full body, white background; empty locations with no people or text).
6. Have the agent write one multi-shot prompt per scene part from the MD file. Include timed shots, acting block (cause / how she hides it / where it leaks), reference tags (@Image), practical light named, shadow-side rule, lens, film stock, and Never list.
7. Generate ~30 seconds first. Check camera, story, acting, colour. Fix the MD file if needed. Regenerate until two batches match and look good.
8. Generate three takes of every part (23 parts in the original).
9. Cut by hand in DaVinci Resolve. Pick best moments across takes. Order pickups. Add air (aerials, metro). Shape rhythm. Agent organises but does not judge the cut well.
10. Send locked cut back to agent. Separate stems (dialogue, practicals, atmosphere, effects). Write original song from brief. Mix by hand. Add titles and subtitles last. Keep spatial audio placement.

## Key Learnings & Replication Notes
Vague words like "cinematic" or "moody" produce generic results. Exact rules (named lamps, shadow-side camera, exact lens, film stock pushed, body-based acting) produce the film.
Acting needs three parts: cause of the feeling, how the character hides it, where it leaks (breath, hands, jaw).
One MD file keeps every shot consistent. The agent writes the long prompts; you do not.
Test 30 seconds before the full run. Mistakes in the MD file repeat across every generation.
Agent is strong at writing and running. Human judgment is still required for the final cut.
Muse Video 2 returns multi-shot scenes with hard cuts, obeys camera and light instructions, carries references, and generates spatial audio with the picture.
Open project with every take, character card, and prompt is available on Higgsfield.

## Raw Links
Video: https://www.youtube.com/watch?v=s2-LIwEI2cQ
Try Muse Video 2: https://higgsfield.ai/ab/mkusbg
Higgsfield connector: https://higgsfield.ai/ab/zoceag
Open project: https://higgsfield.ai/ab/hbfmef
Full guide: https://higgsfield.ai/guides/muse-video-film
MCP setup: https://higgsfield.ai/mcp
