Will be updated with progress updates when I feel like it (and yes the dates are in the US format even though I'm European, blame Windows for that),

7.13.20:

Finished most of if not all of the reworks to the the old code, really happy with that. The original Stand code was written in March of this year, when I just started learning Java and Forge, I was inspired to make a King Crimson Stand in Minecraft and began working on it immediately, unfortunately I made the mistake of learning Java through modding, which was incredibly difficult, fortunately though due to that struggle I now have a very good understanding of both Java and Forge and feel very confident in my code. Overall, I'm much more confident in myself as a programmer after this 50+ commit saga of fixing bad code. As for the progress, it stagnated when I started working on The Hand, this was because I thought Forge 1.16 would release shortly after Minecraft 1.16, like Fabric, unfortunately I was wrong, if had know this sooner I most likely wouldn't have halted all progress on the mod. The Hand is coming together nicely this week, I finally fixed `TheHandEntity#teleportMaster`, managed to do it without asking on the Forge forums this time, been focusing most of my time there helping others and making [snarky remarks](https://forums.minecraftforge.net/topic/88231-how-can-i-view-all-minecraft-server-114-classmethodfieldparam-names-in-such-format-obfuscated-name-deobfuscated-name/?tab=comments#comment-412323) rather than receiving help myself. The Hand will most likely be done this week, after him I think I'll start making Hierophant Green, and no this is not related to Knight's [Steve's Bizarre Survival](https://www.curseforge.com/minecraft/mc-mods/steves-bizarre-adventure) mod getting Hierophant Green, he's just on the list and he seems like the easiest out of all the ones left. Well, it's been, I don't really know how to end these, so see you soon, I guess. 

7.15.20:

All I can say about today is, improved some `HashMaps` and god I hate modeling, I put a lot of work into the models, but I don't enjoy making them at all. I've started making The Hand's model, it'll most likely be finished tomorrow along with his sounds, Hierophant is next. Btw, I've seen some recommendations to make a Discord? You can vote on [this poll](https://www.strawpoll.me/20593836) if you want it, or if you're opposed to it. I'll monitor the votes every now and then.

7.19.20:

Finally finished The Hand's model today, think it turned out nice. What you see now is my second draft of the model, the first one got lost in Blockbench's weird backup system. Hierophant Green will definitely be done faster than The Hand, expect him and the final Stands in the coming weeks. Btw, Discord poll got a few votes, seems everyone wants one, I'll post it here and in the README when it's done.

7.20.20:

Forgot to add The Hand's sounds yesterday, sorry about that, added them today. Starting work on Hierophant Green today, I think he'll have a tail whip attack, emerald splash and a possession ability, I'll think about it some more and start coding when I think the idea is ready. I've been working on the Discord too, It'll be done in the next few days, link goes here and in the README when it's done.

7.23.20:

Hierophant's possession ability is pretty much done! The main functionality is finished, I just need to fix some rendering, I'll do that later today or tomorrow. I'm also thinking about adding a new variable to the Stand capability, I'll think about that and see if it's necessary. Also *probably* fixed a bug with The World and Star Platinum, god do I hate old code, `public static` variables, really? Damn my past self for writing spaghetti code. Also cut out about 60% of `CAerosmithMovePacket`, formerly `CAerosmithControlPacket`, the rename says it all, really. It used to be responsible for Aerosmith's bombs, attacks, rendering, rotation and movement, bombs got moved to `CSyncStandAbilitiesPacket` almost immediately, attacks were deferred to `CStandAttackPacket` as part of the Stand attack rewrite, rendering and rotation both got removed today, as they were useless. The Discord is almost done too, expect it this week or early next week. I think I'll try and update this page more consistently from now on, think it's gonna be cool to look back on and great for everyone following development, I'll probably post these in the Discord when it releases too. See you soon.

7.25.20:

Hierophant's possession ability is 100% done! All the rendering/AI issues have been resolved, he should be finished tommorow or early next week, depending on how much time I have for modeling. You can also see I've been preparing for 1.16, deprecating classes, addding TODO-s, I hope Forge 1.16 releases fully soon so I can port. I've also been looking at Fabric a bit, it looks really nice and lightweight, I'll think about a way to make a port possible, all I can say right now is that Fabric looks amazing! See you in 2 days!

7.26.20:

You know how I said "see you in two days"? Well I underestimated how much free time I would have today, you know what that means, Hierophant Green is done! He only took a week to make (opposed to The Hand, who took a whole month), but I'm still very happy with how he turned out, especially the Emerald Splash. Anyways, Green Day is next, he seems very simple to implement, maybe he'll be done in less then a week, I don't know for sure yet. I've also added Stand head rotations today, they currently match the player's, but can be modified, I had to realign the rotation points of all the models in Blockbench and export them again to make it work though, but I really like the feature. Well, that's all for today, see you when I start development on Green Day.

8.3.20:

Finally finished Green Day! He could've been finished a lot sooner, but I was really busy last week and didn't have any time to model. Next Stand will be announced tomorrow, see you then.

8.9.20:

Finished 20th Century Boy today! Overall, he was pretty easy to implement, and I'm pretty happy with how he turned out. I'm still struggling to find time for development, though I might have some more time this week. As always, the next Stand will be announced tomorrow, Discord might be done then too, signing off.

8.14.20:

Finally finished The Grateful Dead! I'm very happy with how he's turned out, the amazing model is courtesy of Joe B.. This week I've been doing *a lot* of suggestions, and I think they were all necessary improvements to the mod. We're getting closer and closer to release every day, there are only 4 Stands left until release. I also have to implement the desert structure, which is also courtesy of Joe. Anyways, next up, Sticky Fingers! I'm thinking he'll let you zip into the floor and move through it for a short amount of time, maybe he could also let you hide inside of mobs? I'll look into it, in the meantime, have a nice day y'all.