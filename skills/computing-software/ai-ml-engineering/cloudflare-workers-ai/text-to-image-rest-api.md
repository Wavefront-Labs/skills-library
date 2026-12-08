---
id: computing-software.ai-ml-engineering.cloudflare-workers-ai.text-to-image-rest-api
name: text-to-image-rest-api
category: computing-software
field: ai-ml-engineering
product: cloudflare-workers-ai
tags: [cloudflare-workers-ai, workers-ai, cloudflare, text-to-image, image-generation, flux, flux-2-klein, flux-1-schnell, black-forest-labs, rest-api, multipart, base64, neurons, free-tier, prompt-writing, ai-image-labelling, pillow]
level: practitioner
status: draft
description: "Generate images over the Cloudflare Workers AI REST API (FLUX.2 klein 4B, FLUX.1 schnell): request shapes, base64 answer, free daily neurons, and prompts that avoid fake lettering and people."
sources:
  - https://developers.cloudflare.com/workers-ai/models/flux-2-klein-4b/
  - https://developers.cloudflare.com/workers-ai/models/flux-1-schnell/
  - https://developers.cloudflare.com/workers-ai/platform/pricing/
  - https://developers.cloudflare.com/workers-ai/get-started/rest-api/
licence: Apache-2.0
version: 1
updated: 2026-12-08
---
Goal: make photographic images from a script with no GPU and no paid plan, using an existing Cloudflare account and API token, and get
pictures that are safe to put in front of a customer.

Status of this page: the calls, answer shape, timings and prompt lessons below were run on 8 Dec 2026 (22 images). The free allowance and
its reset time are from the pricing page. Marked **unconfirmed** where it was not run.

## The call
`POST https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/ai/run/<model>` with header `Authorization: Bearer <API_TOKEN>`.
The token needs Workers AI permission on the account. Never print the token or put it in a URL.

| Model | Body | Size | Measured |
|---|---|---|---|
| `@cf/black-forest-labs/flux-2-klein-4b` | `multipart/form-data` fields `prompt`, `width`, `height` | set per call; 1344x768 and 1024x768 were run | 6 to 11 s, about 104 neurons at 1344x768 |
| `@cf/black-forest-labs/flux-1-schnell` | JSON `{"prompt": "...", "steps": 4}` | 1024x1024 only | about 2 s, about 58 neurons, visibly weaker |

Both answer JSON; the picture is base64 at `result.image` (a JPEG of about 700 KB for klein). The model page lists klein's input as multipart, so send form fields, not JSON.
It also says klein also accepts input images for editing: **unconfirmed**, not run.

```python
import base64, json, urllib.request, uuid

def generate(account, token, prompt, width=1344, height=768):
    b = uuid.uuid4().hex
    body = b''.join(f'--{b}\r\nContent-Disposition: form-data; name="{k}"\r\n\r\n{v}\r\n'.encode()
                    for k, v in dict(prompt=prompt, width=width, height=height).items()) + f'--{b}--\r\n'.encode()
    req = urllib.request.Request(
        f'https://api.cloudflare.com/client/v4/accounts/{account}/ai/run/@cf/black-forest-labs/flux-2-klein-4b', body,
        {'Authorization': 'Bearer ' + token, 'Content-Type': f'multipart/form-data; boundary={b}'})
    return base64.b64decode(json.loads(urllib.request.urlopen(req, timeout=120).read())['result']['image'])
```

## Staying inside the free allowance
- Every account gets 10,000 neurons a day at no charge, reset at 00:00 UTC. Past that, the Workers Free plan refuses the call and the
  Workers Paid plan bills per 1,000 neurons.
- The answer does not report what a call cost. Keep your own counter per UTC day (a JSON file is enough), add a flat estimate per image
  and stop well short of the limit. At about 104 neurons each that is roughly 90 wide images a day.
- Cost scales with pixel count and steps, so thumbnails asked at 1024x768 cost less than heroes at 1344x768. **Unconfirmed:** the exact
  per-size formula; read the pricing page before relying on a number.

## Store what you serve, not what you got
Resize to the width the slot needs and re-encode: 1344 wide at JPEG quality 80, progressive, is about 70 to 140 KB; an 800-wide card
picture is 50 to 110 KB. With Pillow: `im.resize(...).save(path, 'JPEG', quality=80, optimize=True, progressive=True, comment=b'AI-generated image')`.
The `comment` keeps the origin inside the file.

## Prompts that survive a human look
What the model does well: plated food, drinks in plain glasses, objects on a table, close details with shallow depth of field.
What it gets wrong, and the wording that avoids it:

| Failure seen | Rule |
|---|---|
| Invented lettering on bottles, signs, menus, lanterns | Never ask for anything that carries text. Say plain crockery, plain glasses. End with "no text, no signage, no labels, no logos". |
| People and screens in the background of a bar or dining room, even with "no people" | Do not ask for a room. Ask for a close detail "against a plain black backdrop" or on a table. |
| Wrong tools, extra fingers, a golf putter fused to the turf | No hands, no tools in use. Show finished work, or the object alone. |
| A dish that is the wrong food for the cuisine | Describe the dish the way it is served (vessel, garnish, sides). If you cannot describe it, do not ask for it. |
| A hero with the subject under the headline | Ask for "calm, darker space in the lower left" (or wherever the text sits). |

A prompt of 35 to 60 words works: subject, what it sits on, light, camera angle, then the exclusions and "natural colours, candid
photograph". Keep business names out of the prompt: the model draws them as lettering.

Look at every picture before it is used. In a run of 17, three needed a second attempt (background people, a malformed golf ball, a soup
that read as milk). Build a contact sheet and view it rather than trusting the prompt.

## When the picture stands in for a real business
A generated dish or interior must not read as that business's own photo. Consumer law tests the overall impression, so:
- put a visible tag on each generated picture ("Sample image") and say so in the alt text;
- state once on the page that tagged pictures are AI-made stand-ins;
- keep them out of any gallery of the business's real photos and out of `og:image` and schema.org `image`;
- prefer product close-ups over premises: a fake shopfront or dining room is the claim most likely to mislead;
- add a test that fails when a generated file appears without its tag, so a template change cannot drop it.

## Checks
1. One call returns HTTP 200 and `result.image` decodes to a JPEG of the size asked.
2. The day's counter stops the run before the free allowance, and a new UTC day starts from zero.
3. Stored files are under about 150 KB and open at the stored width.
4. Each picture has been looked at; none shows lettering, people, hands or the wrong subject.
