# Scarlet's Front Page News
### Currently working on my own Video Game: Represent(WIP)
Represent(not the final name), is a 2D platform shooter with RPG elements and dystopian sci-fi setting made in the Godot Engine.
It is still in the very early stages of development, but I am slowly but surely working on a full demo level.
Here is a mid-combat screenshot of the player shooting at an enemy in the recent build of the game.
Soundtrack Demo:
{% include embed-audio.html src="assets/audio/Boss_Rush.wav" %}
Work In Progress Demo Level
<video controls width="100%">
  <source src="{{ '/assets/video/Recording_Represent_Test_1.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support the video tag.
</video>

  In the final game, you will play as either Subject 771-K, Codename: Passion, who wields a shotgun, or Subject 531-D, Codename: Patience, who wields a sniper rifle. Both are experimental super soldiers attempting to escape from the government facility that made them.

Example code snippet
```
# Shoot Gun
		if Input.is_action_just_pressed("ui_click") and gunCD < 0:
			var fire = gun.global_rotation
			# Recoil
			velocity.x += gunPow * cos(fire)
			velocity.y += gunPow * sin(fire)
			# Set Cooldown timer
			gunCD = fireRate
			var bull = bullet.instantiate()
			get_parent().add_child(bull)
			# Bullet Pathing
			bull.position.x = position.x + 100*cos(fire)
			bull.position.y = position.y + 100*sin(fire)
			bull.global_rotation = $Gun/Marker2D.global_rotation
			bull.aim = fire
			bull.team = team
```
Example snippet of Enemy checking if the Player is within line of sight
```
func sightCheck():
	if plerRan:
		var space = get_world_2d().direct_space_state
		var parms = PhysicsRayQueryParameters2D.new()
		parms.from = global_position
		parms.to = pler.global_position
		parms.exclude = [self]
		var check = space.intersect_ray(parms)
		if check:
			if check.collider.name == "Player":
				seePler = true
				print("See Player: ", seePler)
			else:
				seePler = false
				print("See Player: ", seePler)
```
---

### Realm of the Divine Beasts
Realm of the Divine Beasts(RotDB) is an expansive alternate ruleset to Dungeons & Dragons 5th Edition. It combines 5e, 3.5, and my own worldbuilding and takes on various mechanics. It is still a work in progress but the Handbook and Character Sheet displayed here does provide a fully playable Tabletop Role-Playing Game (TTRPG).

<embed src="{{ site.baseurl }}/assets/docs/RotDB_Playable_Alpha_V0.5.2.pdf" width="100%" height="600px" type="application/pdf" />

And this is a makeshift Character Sheet I made from combining the official 3.5e and 5e Character Sheet

<embed src="{{ site.baseurl }}/assets/docs/RotDBCharacterSheetV2.pdf" width="100%" height="600px" type="application/pdf" />

---
### Artwork and Comics

<img src="assets/images/IMG_7479.jpg" alt="Art" width="300">
	<img src="assets/images/58494463896__30B69745-0F43-4845-8BA1-F2D62D971C37.JPG" alt="Art" width="300">
	<img src="assets/images/IMG_5858.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_5633.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_5367.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_5370.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_1034.JPG" alt="Art" width="300">
	<img src="assets/images/IMG_1136.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_1381.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_1978.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_2010.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_2034.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_4007.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_4802.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_5648.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_5649.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_5540.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_5809.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_5903.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_5904.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_5906.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_5930.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_6331.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_6707.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_6750.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_0161.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_1749.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_1748.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_5539.jpg" alt="Art" width="300">
	<img src="assets/images/IMG_1140.jpg" alt="Art" width="300">

---

### Summer Phone Blues
A self-produced and self-published album of music I’ve composed from high school through college. Combining various different genres from classical to electronic.

<iframe width="315" height="315" src="https://www.youtube.com/embed/videoseries?si=5gBFi9cI2xkn8Bu6&amp;list=PLO9FWFVxrHA8" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
