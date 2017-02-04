This page explains some useful maneuvers you can perform with the warp drive to reduce the often excessive delta-V needed to achieve orbit or rendezvous with other targets.

Please note that for simplicity, the descriptions below all assume that your warp drive is operating in Velocity Conservation mode. If yours is in Angular Momentum Conservation mode, you will have to adjust the maneuvers somewhat, which is outside the scope of this page.

# Table of Contents
* [Basics](#basics)
* [General Strategies](#general-strategies)
* [Changing Speed](#changing-speed)
* [Changing Direction](#changing-direction)
* [Changing Inclination](#changing-inclination)
* [Rendezvous with a target](#rendezvous-with-a-target)
* [Achieve Orbit](#achieve-orbit)

***

# Basics

First of all, **forget everything you know about orbital mechanics**!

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

1. Warp around the planet to the point where your orbit is practically a straight line. You do this by warping in a combination of the prograde and radial (inwards) directions. Take care not to go below the minimum altitude!
2. For slowing down, your prograde vector should point _away_ from the planet. For speeding up, it should point _towards_ the planet. If it's in the wrong direction, you need to warp to the opposite side of the planet.
3. Point your ship in the retrograde direction, and increase the warp throttle until your warp speed is about equal to your ship's velocity. Keep adjusting the throttle to maintain this situation until your speed is right.
4. The closer you do this to the planet, the faster your speed will change. But be careful not to get too close or the warp drive will shut down and you'll have _very_ unpleasant re-entry followed by severe lithobraking if your ship is still instact. 
5. Speed changes faster the more massive and the smaller the central body is. For large changes (several km/s and up), warping near the sun is the best place to do it. Just make sure you're not close to overheating. And never try it on Gilly, you'll be doing it for weeks.
6. If keeping this up for a few minutes is too boring, you can also warp retrograde for a bit, cut the throttle, and time-warp until you're back at the original position, and then repeat.

What's happening here is that the planet accelerates the ship towards it, increasing your speed towards it or reducing it away from it. At the same time you're using the warp drive to cancel any actual movement of your ship due to your velocity.

Basically all of the following maneuvers could also be done instead by first reducing your velocity to zero using this technique, and then increasing it again in just the right direction. However usually there's more elegant ways to accomplish this instead.

# Changing Direction

To only change direction but not speed, the easiest way is to enter a circular orbit. This only works if your speed is not higher than the orbital speed at an altitude equal to the planet radius. Otherwise you need to slow down first.

1. Point your ship at the artificial horizon on your navball, just below the prograde or retrograde vector.
2. Slowly warp forward, keeping pointing roughly at the horizon, until your prograde vector also lies on the horizon.
3. At this point, you're either at the apoapsis or periapsis of your orbit.
4. If you're at apoapsis, burn _away_ from the planet until your orbit is circular.
5. If you're at periapsis, burn _towards_ the planet until your orbit is circular.

Now simply wait until your ship has moved along the orbit and the direction is what you wanted.

Note that your velocity will only change to directions within your orbital plane. For other directions, you need to change your inclination at step 3, see the tutorial below.

Also, if your speed is so low that the resulting orbit has a very long orbital period, you can first increase your speed using the previous mini-tutorial, then changing direction, and finally speeding up again.

# Changing Inclination

# Rendezvous with a target

# Achieve Orbit
