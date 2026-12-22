# PixAI vs NovelAI V5: Multi-Character Prompts, Results, and Fixes

*In this PixAI vs NovelAI V5 test, three original anime characters go through five Christmas scenes to compare trait mix-ups, positioning, and consistency.*

<img width="1672" height="941" alt="Anime illustration of three friends smiling together in front of a glowing Christmas tree, with the title PixAI vs NovelAI Multi-Character Test above them." src="https://github.com/user-attachments/assets/ec479f62-ec42-4340-8812-2a1b5d74873a" />

*One Cast, Two AI Generators, a Christmas Multi-Character Test*

Christmas is the season for celebration and group pictures. Think of friends around the Christmas tree, couples sharing hot cocoa, or the whole crew squeezed into one frame. If you draw original characters, this is how you most want to see them together. AI can get one character right easily now, but put two or three in the same scene, and things start to slip.

We found that out quickly. For this test, we created a small cast of original characters, starting with a couple, Peter and Ava. In our very first scene, we asked for Peter, in a brown jacket and cream jeans, and Ava, in a red top and blue jeans, sharing hot cocoa by the tree. The poses and lighting were lovely, but interestingly, Peter came back wearing Ava's outfit.

That's the tricky part of group art. Most AI art generators can put multiple characters in one image, but keeping each person's face, outfit, and place in the scene is harder. For a couple, a group of friends, or a manga panel, you need good control over each person.

So, we decided to test multi-character anime image generation on two different platforms, PixAI and NovelAI. PixAI's blog has already published a [PixAI vs NovelAI comparison](https://blog.pixai.art/en/pixai-vs-novelai-anime-character-comparison-2/) with a two-character scene, and we wanted to push it further with a holiday twist.

To round out the cast, we added their friend Jack, and each Christmas scene we gave them was trickier to generate than the last. Peter and Ava drink cocoa by the tree, make cookies with their positions swapped, and share a close hug, while Jack hands Ava a gift and joins them both for a final party scene.

<img width="2766" height="1234" alt="A collage comparing PixAI and NovelAI across five Christmas scenes with the same three anime characters: sharing cocoa, decorating cookies, exchanging a gift, hugging, and at a party." src="https://github.com/user-attachments/assets/a72b491c-f72d-4d78-850f-54b668d1376e" />

*Five Christmas Scenes, One Cast, Two AI Generators*

After the hot cocoa scene, we switched to the method that suited each platform best. On PixAI, we used Smart Reference with the cast's reference images, and on NovelAI, we gave each character a separate character prompt. We also regenerated the trickier scenes to see whether the same mistakes came back.

Once we prompted each tool the way it expects, both put the right people in the right places (in the image). The difference was in the details.

PixAI kept all three characters looking like themselves in every image. NovelAI staged the busiest scene most naturally but kept redrawing smaller details, like Peter's jacket and Jack's man bun. The biggest surprise was the close hug. We expected the overlapping bodies to cause a mix-up, but neither platform swapped a single piece of clothing.

Here's a quick look at who each tool suits best:

- **Keeping a recurring cast consistent:** PixAI's references kept every character recognizable from scene to scene, so it's the stronger pick here.
- **Staging busy group scenes:** NovelAI gave us the clearest storytelling shots, thanks to its position controls and interaction tags.
- **Getting started quickly:** If you'd rather skip tag syntax, PixAI is easier to learn, since plain sentences and reference images did most of the work.

In this article, we'll compare how each platform handles prompts with several characters, walk through all five scenes side by side, and share the fixes and costs that came with them. Let’s get started!

*Disclosure: This article was created in collaboration with PixAI. We ran our tests on December 16 and 17, 2026. On PixAI, an anime-focused AI art platform, we used the Tsubaki.3 model on the Starter plan. On NovelAI, a storytelling and anime image platform, we used the curated V5 model in Anime mode on a free account, which came with 30 generations. Five scenes can't show everything either tool can do, so treat these results as a snapshot rather than a final ranking.*

## PixAI vs NovelAI at a Glance

Before we get into the Christmas scenes, here's a table summing up how PixAI and NovelAI handled our cast, from prompting and placement to cost.

<img width="2400" height="1798" alt="A comparison table of PixAI and NovelAI covering prompting, character placement, interactions, trait mix-ups, consistency, style, learning curve, and cost." src="https://github.com/user-attachments/assets/54f262bf-5283-4db8-ad89-9e9328c911d4" />

*PixAI vs NovelAI Compared Across All Five Scenes*

## How Each Platform Handles Multi-Character Prompting

To see how each platform handles multiple characters, we started with a simple scene of two characters sitting together and drinking hot cocoa. Let's take a look at how it turned out.

### The Prompt Fields

First, here's how the two platforms set up a prompt with more than one character. PixAI keeps everything in one prompt box. And when you’re using a model like Tsubaki.3, it comes with a smart reference option to add reference images.

Prompting NovelAI for multiple characters works differently. It splits the same scene across a base prompt and a separate prompt box for each character, each with its own position setting. But for the initial test, we used only the base prompt field.

Here's how it looks on [PixAI](https://eap.pixai.art/go/abirami):

<img width="1366" height="768" alt="PixAI image generator interface showing a natural-language prompt for a character." src="https://github.com/user-attachments/assets/349996a7-3af9-4f66-8799-6f38287cd77b" />

*PixAI’s User Interface With Visible Prompt Field*

And here's NovelAI:

<img width="1366" height="768" alt="NovelAI image generation interface showing a base prompt field and prompt to generate the character Ava." src="https://github.com/user-attachments/assets/f930824e-5fee-4cd8-a80a-20be2ead0d16" />

*NovelAI’s User Interface With Prompt Field To Generate A Character*

### Meet The Cast: Single Character Generation

With the prompt fields covered, let's meet the cast. Peter, Ava, and Jack each got a solo reference image on both platforms, made from the same prompt. PixAI's versions matched every trait we asked for, and we used those images in Smart Reference to create other images.

<img width="1920" height="1203" alt="Three anime characters standing by Christmas trees, labeled Peter, Ava and Jack, with tags marking each one's hair and outfit." src="https://github.com/user-attachments/assets/b9de008c-dc37-4a2a-8d48-cf6864caf0e0" />

*Meet the Cast: Peter, Ava and Jack in PixAI*

Even with one character in the frame, NovelAI added details we hadn't asked for, like red heels for Ava, an earring for Jack, and only a faint grid on his checkered shirt. You can also use images as reference images in NovelAI, but we had trouble with it (except for the hot cocoa image; the reference images didn’t load for other tests), so we used the separate character prompt option instead.

Take a look at the single character images we created using NovelAI for our cast:

<img width="1920" height="1088" alt="Three anime characters in a Christmas living room, labeled Peter, Ava and Jack, with tags marking each one's hair and outfit, and a red tag noting the red heels NovelAI added to Ava." src="https://github.com/user-attachments/assets/8d15ef83-a3aa-45b1-9906-46284f99e02b" />

*The Same Cast in NovelAI, With a Few Extras*

To compare the two platforms fairly, we checked every image against the same list:

- **Traits checked:** We tracked Peter's black hair, brown jacket and cream jeans, Ava's red earrings, red top and blue jeans, and Jack's blond man bun, checkered shirt and black jeans.
- **What counted as usable:** An image passed only if every character kept their own traits, position, and action.

### Same Prompt For Both Platforms

We started with a simple piece of two-character AI art, Peter and Ava sharing hot cocoa by the tree. Both platforms got the same prompt, plus the cast images each one had made, through Smart Reference on PixAI and NovelAI's own reference option. Take a look at the prompt we used:

```text
Two characters and no one else in the frame: the man from the first reference image and
the woman from the second reference image, sitting together on the floor in front of a
Christmas tree. Keep their faces, hairstyles, and outfits exactly as shown in the
references.

On the left, the man sits cross-legged, turned slightly toward the woman. He holds a cup
of hot cocoa in both hands and smiles warmly at her.

On the right, the woman sits with her legs tucked to one side, turned slightly toward
the man. She holds a cup of hot cocoa in both hands and smiles back at him.

Behind them is a decorated Christmas tree with warm fairy lights and wrapped presents
underneath, in a cozy living room. Soft warm light from the tree lights the room. Full
bodies visible, clean, detailed anime art.
```

PixAI handles plain sentences well, written the way you'd describe a scene to an artist. The order of the sentences is also crucial, so we followed PixAI's guide for [prompting two characters](https://blog.pixai.art/en/two-character-prompt-no-lora/) without a LoRA.

We started with how many people are in the frame, then where each one stands and what each is doing, and ended with the setting and lighting. Smart Reference carried each character's look, so we didn't have to retype their descriptions.

<img width="2000" height="1110" alt="Two anime illustrations of a couple holding hot cocoa in front of a Christmas tree. In the PixAI version, each wears their own outfit. In the NovelAI version, the man wears the same red top and blue jeans as the woman." src="https://github.com/user-attachments/assets/66f8e827-ae9c-409d-ac74-a000477637da" />

*Same Prompt, Two Results: NovelAI Swaps Peter's Outfit*

With PixAI, the result looked great. Both characters kept their outfits and sat on the correct sides, smiling over their hot cocoa. Its only miss was Ava's pose. She sat cross-legged instead of with her legs tucked to one side.

And in NovelAI's version, Ava's pose was right, and the image had a lovely anime feel. But Peter came out in Ava's red top and blue jeans. NovelAI also added red heels we didn't ask for and swapped the cozy living room for curtains and a bare floor.

### Separate Character Prompt Fields in NovelAI

Since NovelAI reference images were giving us trouble, we decided to rebuild the prompt. For NovelAI, multiple characters work best with a more structured setup.

You can write a base prompt for the scene, then a separate tag-based prompt for each character. A position grid sets where each person stands, 'source#' and 'target#' tags say who is acting on whom, and each character can have their own negative prompt field as well.

Here's the base prompt we used, covering the room, the tree, the lighting, and the cups both characters hold:

```text
1boy, 1girl, couple, sitting on floor, indoors, cozy living room, christmas tree,
christmas ornaments, fairy lights, wrapped presents, warm lighting, night, holding cup,
hot chocolate, full body, anime
```

Next came Peter's character prompt, with only his own look and pose. The 'mutual#eye contact' tag at the end tells NovelAI that the two of them are looking at each other:

```text
1boy, young man, black hair, short hair, messy hair, textured bangs, brown jacket, open
jacket, white t-shirt, beige jeans, sitting, crossed legs, holding cup with both hands,
warm smile, mutual#eye contact
```

And here's Ava's, keeping her red earrings, red top, and blue jeans in a box of their own:

```text
1girl, young woman, brown hair, [shoulder-length hair], hair behind ear, red earrings,
red shirt, blue jeans, sitting, legs to side, holding cup with both hands, smile,
mutual#eye contact
```

Here's the result, with the shared-prompt version on the left and the character-prompt version on the right:

<img width="2000" height="1110" alt="Two NovelAI illustrations of a couple with hot cocoa by a Christmas tree. In the first, the man wears the woman's red top and jeans. In the second, he wears a brown cardigan, white T-shirt, and cream trousers, and she wears a red top and jeans." src="https://github.com/user-attachments/assets/1d4dc4eb-1988-4bb6-b97f-4e894a109d0a" />

*NovelAI Character Prompts Fix the Outfit Swap*

This time, the results were really good. Peter was back in his white T-shirt and cream trousers. Ava kept her red top, jeans, and earrings, and the cozy living room returned. The one slip was Peter's jacket, which came out as a knit cardigan (but that's ok).

## More Hands-On Generation Tests

Now let's look at more hands-on tests between the two platforms. For every scene from here on, we used Smart Reference on PixAI and character prompts on NovelAI.

### Swapped Positions and a New Camera Angle

Next, Peter and Ava moved to the kitchen to decorate cookies. We made two versions of the scene on each tool. The first had Ava on the left at eye level, and the second had Peter on the left, seen from above. This tests whether each tool follows your positions or just falls back on a default arrangement.

PixAI got both right. Each character stayed on their assigned side in both angles, and every outfit detail held, from Peter's brown jacket to Ava's red earrings.

<img width="2000" height="1110" alt="Two PixAI illustrations of Peter and Ava decorating Christmas cookies in a kitchen; in the first, Ava stands on the left at eye level, and in the second, Peter stands on the left in a high-angle view, both keeping their outfits." src="https://github.com/user-attachments/assets/7a7609e4-2538-4ba8-9ea0-43f9a9a7f4c9" />

*PixAI Keeps Peter and Ava on the Right Sides From Both Angles*

The position grid on NovelAI worked just as well, putting each character exactly where we set them. The clothes were less steady, though. In one version, Peter's brown jacket became a light tan zip-up with a hood, and Ava's blue jeans looked dark grey in the overhead shot.

<img width="2000" height="1110" alt="Two NovelAI illustrations of Peter and Ava decorating Christmas cookies in a kitchen; Ava stands on the left in the eye-level version and on the right in the high-angle version, while Peter wears a light tan jacket instead of brown." src="https://github.com/user-attachments/assets/fc70835b-6ae4-46a4-98bd-94c7d7f63439" />

*NovelAI Nails the Positions but Changes Peter's Jacket*

Overall, all four images looked great and came out as expected. Both platforms handled the swapped sides and the new camera angle on the first try. The only real difference was how closely each kept the outfits.

### Handing Over a Christmas Gift

Jack joins the story here, handing Ava a present, so there's a clear giver and a clear receiver. On PixAI, that went into one sentence in the prompt. Here's that part of the prompt:

```text
On the left, the man holds out a small wrapped present with a red bow in both hands,
offering it to the woman with a friendly smile. On the right, the woman reaches out with
both hands to take the present from him, smiling in surprise.
```

On NovelAI, the exchange went into interaction tags. Jack's character prompt carried his look, the gift in his outstretched arms, and 'source#giving' to mark him as the one handing it over:

```text
1boy, young man, blonde hair, hair bun, single hair bun, blue shirt, plaid shirt,
checkered shirt, black jeans, holding gift, outstretched arms, smile, source#giving
```

Ava's prompt paired with his through 'target#giving', which made her the one receiving the present as she reaches out in surprise:

```text
1girl, young woman, brown hair, shoulder-length hair, hair behind ear, red earrings, red
shirt, blue jeans, reaching out, surprised, smile, target#giving
```

<img width="2000" height="1110" alt="Two anime illustrations of Jack handing Ava a wrapped Christmas present in a living room; in PixAI's version, he has a high blond bun and dark blue check shirt, and in NovelAI's version, he has a low bun and light blue gingham shirt and faces away from the camera." src="https://github.com/user-attachments/assets/22062295-cdca-4b16-ad6a-b45127e69013" />

*Both Tools Get the Gift Exchange Right, But Only PixAI's Jack Matches His Reference*

The exchange came out right on PixAI. Jack holds the present out with both hands while Ava reaches in to take it, and he looks just like his reference image, from his high bun to his dark blue check shirt and black jeans.

The interaction tags on NovelAI worked just as well. Jack offers the box, and Ava raises her hands to take it. Jack himself looked different, though. Without a reference, his bun dropped to the back of his head, his shirt turned into light blue gingham, and he ended up mostly facing away from the camera.

Both tools understood who was giving and who was receiving on the first try. The difference was in how closely Jack matched the character we designed.

### AI Anime Couple Generator Test: A Close-Contact Pose

For the couple pose, Peter hugs Ava from behind at a snowy window. When bodies overlap like this, clothes and accessories are most likely to bleed from one person to the other. On PixAI, we made this scene with the [AI couple generator](https://pixai.art/ai-tools/dual-character-generator), which [combines two characters](https://blog.pixai.art/en/new-feature-duo-character-generator/) into one interaction image. On NovelAI, we tagged Peter as “source#hug from behind” and Ava as the target.

The romantic-looking image that we got was from PixAI. Peter wraps his arms around Ava as they lean cheek to cheek, and both keep every detail of their outfits. We didn’t use a prompt for this since 'Hug from behind' was already available as a template.

NovelAI followed the scene closely using the character prompts, with Peter hugging Ava from behind as she looked out at the falling snow. Her red top, jeans, and earrings stayed hers, while Peter's brown jacket came out tan again.

<img width="2060" height="866" alt="Peter hugs Ava from behind in PixAI, on a snowy street, and in NovelAI, at a snowy window." src="https://github.com/user-attachments/assets/8d431a1d-3c74-4c20-8551-99db96f846f1" />

*No Outfit Mix-Ups, Even in a Close Hug*

This was the scene we expected to break, and neither platform swapped a single piece of clothing.

### The Whole Cast in One Christmas Story Scene

Finally, all three friends end up at the party. Peter hangs the star, Ava takes a photo, and Jack brings in the cocoa. That's three people, three positions, and three actions in one image. On PixAI, we gave Smart Reference all three cast reference images and tied one trait to each action in the prompt, such as "the first man with a brown jacket," so it was clear who did what.

Every character in the PixAI version looked exactly like their reference, with the richest anime look of the whole test. Everyone was doing the right thing, but the staging was flat. The three stood in a row facing the viewer, Ava's phone pointed at the camera (viewer) instead of at Peter, and the shot cut off at the knees. We’ll edit this image later.

The moment was staged more naturally in NovelAI. The camera looks over Ava's shoulder, her phone screen shows the tree, and Jack walks in through the doorway with the tray. It slipped on the details, though, adding a second star to the tree while Peter held one, turning his jacket dark grey, and dropping Jack's bun to the back of his head.

<img width="2313" height="890" alt="Peter, Ava, and Jack at a Christmas party in PixAI vs NovelAI, hanging the star, taking a photo, and carrying cocoa." src="https://github.com/user-attachments/assets/f0ba290b-3664-442c-a4ff-0fc71bfc8eba" />

*PixAI Nails the Characters, NovelAI Nails the Staging*

Both tools kept the scene to exactly three people with no traits crossing between them. Neither gave Jack the three mugs of hot cocoa we asked for.

### Anime Character Consistency Across Every Scene

Across a comic or a holiday series, the cast has to read as the same people in every image. Lined up side by side, PixAI's scenes passed that test. Peter, Ava, and Jack looked like themselves in all the images that we made, because Smart Reference carried their exact look from one scene to the next. If that's your main goal, references are one of the methods PixAI's [guide to character consistency](https://blog.pixai.art/en/pixai-character-consistency-3-beginner-methods/) recommends for keeping a cast steady.

Setting this up took one step per scene. All we had to do was upload the cast images to Smart Reference and write the scene around them. Here’s what it looks like:

<img width="746" height="665" alt="PixAI's Smart Reference panel with Peter, Ava, and Jack's reference images uploaded above a scene prompt." src="https://github.com/user-attachments/assets/0a553d11-4bd9-4ba0-bcc4-4e3427860f15" />

*PixAI's Smart Reference Holds the Cast's Look*

Every trait we listed made it into the NovelAI images, but with only text prompts to work from each time, everything else changed from scene to scene. Peter's brown jacket became a cardigan, then a tan zip-up, then dark grey, and Jack's bun and shirt changed between scenes. But it was still consistent enough to identify the same character.

All of NovelAI's consistency came from the character prompts, with each person's traits written out in their own character prompt box:

<img width="397" height="346" alt="NovelAI's character prompt fields with separate tag-based descriptions for each character." src="https://github.com/user-attachments/assets/0e296ab0-9c60-4502-9207-9a79441b49d4" />

*NovelAI Relies on a Written Prompt for Each Character*

## Common Multi-Character Problems and How to Fix Them

The more people you add to a scene, the more ways it can go wrong. The party scene showed most of them at once, from a phone aimed the wrong way to an extra star and missing mugs. None of these ruined an image, but they're typical of any group scene.

Here's what helps:

- **Traits jumping between characters:** Give each person their own block of description, or their own character prompt on NovelAI, so one person's clothes don't spill onto another.
- **Details changing from scene to scene:** Use reference images where you can, because text keeps only the traits you list and redraws everything else.
- **The wrong person doing the action:** Attach one key trait to each action, like "the man with a brown jacket," so the tool knows who does what.
- **Actions aimed the wrong way:** Name the target of the action directly, such as "pointing her phone at him."
- **Extra or missing objects:** State exact counts like "three mugs," add duplicates to the negative prompt, and regenerate if needed.
- **Framing that ignores the prompt:** Ask directly for "full body, feet visible," or fix the result afterward with an editor.

To try that last fix, we took PixAI's party image into [Edit Pro](https://blog.pixai.art/en/pixai-edit-pro-ai-image-editor/) (PixAI’s image editing model for editing anime images) and asked it to turn Ava's phone toward Peter, without touching anything else. This is the edit prompt we used:

```text
Edit this image. Keep all three characters, their faces, hairstyles, outfits, poses, and
the whole background exactly the same.

Change only these two things:

1. The woman in the red top on the left turns slightly toward the man placing the star
on the tree and points the back of her phone at him so she is clearly taking a photo of
him. Keep her laughing expression, red earrings, and blue jeans.

2. Add a third mug of hot cocoa on the tray held by the blond man on the right, matching
the other two mugs.
```

The result came out well, though not perfectly. Edit Pro added the missing third mug to Jack's tray and turned Ava toward Peter, leaving the rest of the scene intact. She's holding the phone the other way around, though, so it looks more like she's showing him the screen than taking his photo. It still reads naturally, just not quite as the moment we described.

<img width="1672" height="941" alt="Before and after Edit Pro: Ava turns toward Peter with her phone screen facing him, and Jack's tray now holds three mugs." src="https://github.com/user-attachments/assets/5a073512-ef8f-4fb5-81a9-37269f8463dc" />

*Edit Pro Adds the Third Mug and Turns Ava Toward Peter*

## Pricing and Workflow in PixAI vs NovelAI

NovelAI's free account covered our whole test, with 30 generations to start (when we first signed up). Free allowances can change, so check what's on offer when you sign up.

On PixAI, every generation cost credits, and the cost rose with each reference image. With Tsubaki.3, a solo character cost 4,400 credits, a two-character scene with Smart Reference cost 5,800, and the three-person party cost 6,700. The couple image and the Edit Pro edit cost the most, at 8,000 credits each. Those references were also what kept Peter, Ava, and Jack consistent, so for a recurring cast, the extra cost pays off, and PixAI's [membership guide](https://blog.pixai.art/en/pixai-membership/) shows which plan fits that kind of regular use.

As for workflow, PixAI asked less of us. Reference images and a well-structured prompt gave us recognizable characters on the first try in most scenes. NovelAI needed its full setup for every image, but in return it gave us more direct control over who stood where and who did what.

## PixAI vs NovelAI: Which Should You Choose?

Based on what we saw, it comes down to whether you care more about the characters or the staging. Here's how that plays out for different creators:

- **OC creators building a cast:** PixAI's smart reference kept Peter, Ava, and Jack looking the same in every scene, which matters most for a series.
- **Fan artists making couple pieces:** Both tools handled the close hug without mixing up outfits, so choose by the art style you prefer.
- **Manga and comic creators:** NovelAI's position grid and interaction tags gave the clearest storytelling shots, but expect to spend time keeping outfits consistent between panels.
- **Beginners:** PixAI's plain-language prompts and references were much quicker to learn than NovelAI's tag syntax.
- **Tag-fluent users who want control:** NovelAI rewards its extra setup with more precise placement and interactions.

PixAI isn't the right choice for everyone, and NovelAI's party scene had the best composition of the whole test. But if your goal is the same cast across many illustrations, PixAI got us there with less effort. You can try it with your own characters using [PixAI's Tsubaki.3 model](https://eap.pixai.art/go/abirami2).

## Frequently Asked Questions in PixAI vs NovelAI

While testing, a few questions kept coming up about what each tool can do with two-character AI art and bigger group scenes. Here are short answers, based on what we saw in our five Christmas scenes:

- **Can NovelAI handle multiple characters?** Yes. In our test, NovelAI's V5 model handled two and three characters in one image, and it staged the party scene more naturally than PixAI did. The catch is how you prompt it. With one shared prompt, Peter ended up in Ava's outfit, and giving each person their own character prompt fixed it.
- **How do NovelAI character prompts work?** You write a base prompt for the scene, then a separate prompt with each character's traits. A position grid places each person, source# and target# tags say who is acting on whom, and undesired content for each character keeps out details you don't want. It takes more setup than one written description, but it keeps each person's traits apart.
- **How do I keep anime character consistency across scenes?** Reference images made the biggest difference for us. With Smart Reference on PixAI, Peter, Ava, and Jack looked the same in every scene. Working from text alone, NovelAI kept the traits we listed but changed details like Jack's bun and Peter's jacket. Writing each description the same way every time also helps.
- **What's the best AI anime couple generator?** That depends on your project. In our close-hug test, both tools kept the couple's outfits separate. PixAI's AI couple generator gave the more polished anime look and kept both characters closest to their references, while NovelAI stuck to our window setting. For couple art of your own original characters that needs to look the same every time, PixAI was the better fit in our test.
