# Overview

`TB-60` part was created to allow towing vessels. It's really good in this matter, but there are caveats. This part is an _active_ part, it actively tries to assist in the towed vessel steering. The drawback of that behavior is that this part must know the relative orientation between the tow track and the vessel being towed. You may think it's always obvious, but if you think about a vessel in 3D world, it'd be not so obvious. Long story short, TB-60 _has limitations_! If you try to use it, and don't satisfy the required prerequisites, then you'll get troubles. Up to the vessels destruction. Read thru this document to minimize the side effects.

# Part and the target port orientation

It's vital to have both parts aligned with regard to the celestial body gravitation direction (I hope you don't use this part on orbit). The towbar expects that _up_ direction of both parts, the towbar and the target port, are actually rotate so that their "up" direction relate to the gravity force direction. If this condition is not met, expect weird behavior. At the very least, you should expect a momentum applied on the link on attach. If you're lucky, it won;t destroy your vessels.

The best way to achieve the right orientation is to attach TB-60 and the target port via the stack attach nodes. If you use `KIS`, then simply switch to stack attach mode. Most vessels are aligned along Z-axis, which is the stack one. So attaching TB-60 and its target along this axis is usually safe.

# PhysX limitation

Even if you did everything right, PhysX may have some surprises. Save game before attaching! Once attached and (hopefully) nobody get hurt, you can use the part safely. However, the very moment of attaching is always a risk. There are to many reasons of how the things may go wrong to try describing them here. Try, and if it didn't work, then re-try.

# Future plans

To make it clear. I _don't_ think that the current behavior of the part is good. I hope to get it fixed one day. However, this day is not yet determined. From the technical standpoint, implementing a towbar that will never fail is very complicated, and is likely not feasible at all. Today towbar only considers two parts: source and target. In order to solve the equation, extra condition must be considered: source vessel orientation, target vessel orientation, and the celestial body gravitation. Not feasible as of today.