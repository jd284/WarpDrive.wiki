This page explains some useful maneuvers you can perform with the warp drive to reduce the often excessive delta-V needed to achieve orbit or rendezvous with other targets.

Please note that for simplicity, the descriptions below all assume that your warp drive is operating in Velocity Conservation mode. If yours is in Angular Momentum Conservation mode, you will have to adjust the maneuvers somewhat, which is outside the scope of this page.

# Table of Contents
* [Basics](#basics)
* [General Strategies](#general-strategies)
* [Changing Speed](#changing-speed)
* [Achieving Orbit](#achieving-orbit)
* [Matching Planes](#matching-planes)
* [Rendezvous with a target](#rendezvous-with-a-target)
* [Changing Direction](#changing-direction)

***

# Basics

First of all, **forget everything you know about orbital mechanics!**

This is because normal burns for orbital maneuvers change your _velocity_ while keeping your position (relatively) constant, but the warp drive changes your _position_ while maintaining velocity.

Therefore, many warp maneuvers work completely opposite to everything you've learned in KSP.

For the warp drive, distance is nothing, and velocity is everything.

Note: To fully understand the explanations here, some basic knowledge of [vector algebra](https://en.wikipedia.org/wiki/Vector_algebra) is very helpful. But even without that, the mini-tutorial for each maneuver should be easy enough to follow even if you don't quite follow the math or physics background.

# General Strategies

Because the warp drive can't change your velocity, you will generally first have to get your velocity right before heading to your target.

If you don't want to expend a lot of fuel and do the change the hard way, you can instead let gravity do it for you. It's free after all! In standard orbital mechanics, the only way to save delta-V this way is using gravity assists.

However for warp maneuvers, you don't need delta-V in the usual meaning of the term, but a particular change of your velocity vector. This is what gravity constantly does on your ship during the entire orbit. As your place within the orbit gets closer to the planet, your speed will increase and vice versa. And your prograde direction changes to follow the curve of the orbit, changing the direction of your velocity vector.

The trick for most maneuvers is to find the right place so that these changes to your velocity vector happen in just the right way, and only afterwards warp to where you really wanted to go.

For example, when trying to rendezvous with a target (a ship or a moon), you find the place where gravity makes your relative velocities go down, similar to the normal burn to match velocities near the target, except now you're doing it far away from your target in the place where gravity can do it for you. And when gravity is done, you'll quickly warp to your target and you'll need to do no more than a minor correction to match velocities.

# Changing Speed

This section explains how you can change your prograde speed, without changing direction. This can be useful when you have to speed up or slow down to achieve orbit.

1. Warp around the planet to the point where your orbit is practically a straight line. You do this by warping in a combination of the prograde and radial (inwards) directions. Take care not to go below the minimum altitude of the warp drive!
2. For slowing down, your prograde vector should point _away_ from the planet. For speeding up, it should point _towards_ the planet. If it's in the wrong direction, you can time-warp through apoapsis and back down (if you're going up), or you need to warp to the same spot on the opposite side of the planet.
3. Point your ship in the retrograde direction, and increase the warp throttle until your warp speed (from the part info window) is about equal to your ship's velocity. Keep adjusting the throttle to maintain this situation until you reach your target speed. Note that reducing the thrust limiter can help in adjusting the throttle properly.
4. The closer you do this to the planet, the faster your speed will change. But be careful not to get too close or the warp drive will shut down and you'll have a _very_ unpleasant re-entry followed by severe lithobraking if your ship was still instact. 
5. Speed also changes faster the more massive and the smaller the central body is. For large changes (several km/s and up), warping near the sun or maybe Eve is the best place to do it. Just make sure you're not close to overheating. And never try it on Gilly, or you'll be doing it for weeks.
6. If keeping this up for a few minutes is too boring, you can also warp retrograde for a bit, cut the throttle, and time-warp until you're back at the original position, and then repeat.

What's happening here is that the planet accelerates the ship towards it, increasing your speed towards it or reducing it away from it. At the same time you're using the warp drive to cancel any actual movement of your ship due to your velocity, so that you basically "hover" in place above the planet while it changes your speed.

Basically all of the following maneuvers could also be done instead by first reducing your velocity to zero using this technique, and then increasing it again in just the right direction. However usually there's more elegant or reliable ways to accomplish this instead.

# Achieve Orbit

This tutorial explains how to enter a circular orbit.

1. If you want to orbit at a particular altitude, find out or estimate the required orbital speed, for example using the formula at [Tutorial: Basic Orbiting](http://wiki.kerbalspaceprogram.com/wiki/Tutorial:_Basic_Orbiting_(Technical)#Stabilizing_your_orbit). Otherwise just remember, lower orbit equals higher speed.
2. [Change to the right speed](#changing-speed) as explained above. Even if you don't care about the orbit altitude, if your speed is higher than the orbital speed at an altitude equal to the planet radius, you also need to slow down first, or the warp drive will shut down before you achieve orbit!
3. Point your ship roughly at the artificial horizon on your navball, just above the prograde or retrograde vector, whichever of these is in the _brown_ half of the navball. If it's easier to see, you can also point below either the radial in or out marker, whichever is in the _blue_ half of the navball.
4. Slowly warp forward, keeping pointing roughly at the horizon, until your prograde indicator also lies on the horizon.
5. At this point, you're either at the apoapsis or periapsis of a still elliptical orbit.
6. If you're at apoapsis, burn straight _away_ from the planet (90 deg pitch in the blue) until your orbit is circular.
7. If you're at periapsis, burn directly _towards_ the planet (-90 deg pitch in the brown) until your orbit is circular.
8. If somehow you find that you're going retrograde instead, just warp around the planet to the place exactly opposite your current position. No need for a 180 deg plane change when you've got a warp drive!

# Matching Planes

To change inclination with the warp drive, forget about the AN/DN markers. You will perform the maneuver far away from these markers!

1. To match planes with your target, the goal is to find a place along your orbit where both your orbits are parallel to each other. There are always two such places roughly in the middle between the AN/DN markers. Either place is fine, or just pick the closer one.
2. Finding this place is easy in map mode. Set the focus to the central planet, then rotate and tilt your view until you can find a place where both orbital curve touch tangentially, instead of crossing each other or having any separation.
3. Place a maneuver node at this place. Now rotate the view back so that the node is on the left or right side of the planet.
4. Pull whichever of the normal or anti-normal handles of the maneuver node points towards the target orbit. Note that this is only for knowing when to start warping and in which direction, we're not doing a regular orbital maneuver! So it doesn't matter how much delta-V your node has.
5. Point your ship to the maneuver node and time-warp to the maneuver.
6. Set your (auto-)pilot to hold the ship at the normal or anti-normal direction corresponding to the maneuver node. Delete the maneuver node if you like, we'll no longer need it and it'll only be confusing.
7. Slowly warp forward in a way that your ship rotation can follow the rotation of your orbit, and watch the AN/DN nodes for your relative inclination. Stop warping when the relative inclination no longer goes down.

Depending on how accurately you found the right place to start warping, you can get the relative inclination all the way down to 0 degrees, or less accurately it might not go below 0.5 or 1  degree. In that case you can repeat the maneuver, or deactivate the warp drive and do the remaining plane change the usual way, but now _at_ the AN/DN nodes!

# Rendezvous with a target

To rendezvous with a target, be it another ship or a moon or planet, will consist of several of the above maneuvers. Basically the idea is to kill your relative velocities using these maneuvers, and then quickly warp to your target with the velocity already correct.

This tutorial works best when the target has a fairly short orbital period, because you will spend up to half an orbital period to match velocities. For targets such as planets or moons with very long orbital periods, it is often better to just roughly reduce relative velocity by [changing speed](#changing-speed), and doing the remainder with the above maneuver to [achieve orbit](#achieve-orbit) instead after you've warped into their SOI.

Note also that if you plan to enter orbit around your target, you do not want to kill the relative velocity completely or you will enter the SOI with 0 m/s velocity. Now this isn't necessarily a bad thing, it just means that to enter orbit you will first have to increase your velocity again that you so painstakingly reduced in the previous step. Better to just leave the relative velocity equal to the orbital velocity around your target.

This assumes that your target is in a circular or only mildly elliptical orbit. For highly eccentric orbits or those with very long periods, it will be easier to first kill your speed and then accelerate in the direction of your target's velocity using the first tutorial.

We will do this maneuver in a completely counter-intuitive way: we will enter the same orbit as the target but  _retrograde_! The reason for this is that if we matched the orbit normally, there would never come a time where both vessels have a zero relative velocity, whereas with a retrograde orbit it happens twice per orbit.

1. [Match speeds](#changing-speed). In the first maneuver, you will change your speed, regardless of direction, to that of your target as indicated in the map view.
2. [Match planes (retrograde)](#matching-planes). Next, match planes with your target as explained above, but warp in the opposite direction so that your inclination increases to 180 degree instead.
3. Match orbits, but mirrored. Imagine a mirror standing at the AN/DN nodes, and warp towards the mirrored position corresponding to your current target's position. Basically you're trying to get the orbits to be near perfect mirror copies of each other. If your target has a fairly elliptical orbit, it may be easier to first match planes regularly, match the orbits, and then do a 180 degree plane change anywhere.
3. Match velocity. Switch your navball to target, and just time-warp until your relative velocity is near zero. It's not a problem if it increases at first, but after less than half an orbit, there should've been a point where your velocities match.
4. Now warp to the target. Take care to go around the planet and not straight through it or even just below the minimum altitude!

You might still need to do a minor correction burn, but mostly you should've achieved a perfect rendezvous!

# Changing Direction

To only change direction but not speed, the easiest way is to just enter a circular orbit.

Note that if you're changing direction to [rendezvous with a target](#rendezvous-with-a-target), that tutorial will generally work better instead.

1. [Achieve a circular orbit](#achieve-orbit).
2. If the final velocity is in a different orbital plane, [change your inclination](#matching-planes) appropriately.
3. Wait until your ship has moved along the orbit and the direction is what you wanted.

Also, if your speed is so low that the resulting orbit has a very long orbital period, you can first [increase your speed](#changing-speed), then change direction, and finally speed up again. But in that case it may be easier to kill entirely kill your speed, and then speed up in the desired direction.
