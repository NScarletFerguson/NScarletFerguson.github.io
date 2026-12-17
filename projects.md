<details>
  <summary><h3>Summer Phone Blues</h3></summary>

  <p>A self-produced and self-published album of music I’ve composed from high school through college. Combining various different genres from classical to electronic. Most of the songs were worked on in whatever time I could find between classes or long car rides with family. The full album can be found on Youtube at this link.</p>
  
  <p><a href="https://www.youtube.com/playlist?list=PLO9FWFVxrHA8" target="_blank">Link to Full Album</a></p>


  <iframe width="315" height="315" src="https://www.youtube.com/embed/videoseries?si=5gBFi9cI2xkn8Bu6&amp;list=PLO9FWFVxrHA8" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


</details>

<details>
	<summary> <h3> Artwork and Comics </h3> </summary>
	<img src="assets/images/IMG_7479.jpg" alt="Art" width="200">
	<img src="assets/images/58494463896__30B69745-0F43-4845-8BA1-F2D62D971C37.JPG" alt="Art" width="200">
	<img src="assets/images/IMG_5858.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_5633.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_5367.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_5370.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_1034.JPG" alt="Art" width="200">
	<img src="assets/images/IMG_1136.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_1381.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_1978.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_2010.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_2034.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_4007.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_4802.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_5648.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_5649.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_5540.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_5809.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_5903.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_5904.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_5906.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_5930.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_6331.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_6707.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_6750.jpg" alt="Art" width="200">
	<img src="assets/images/IMG_0161.jpg" alt="Art" width="200">

</details>

<details>
  <summary><h3>Realm of the Divine Beasts</h3></summary>
  Realm of the Divine Beasts(RotDB) is an expansive alternate ruleset to Dungeons & Dragons 5th Edition. It combines 5e, 3.5, and my own worldbuilding and takes on various mechanics. It is still a work in progress but the Handbook displayed here does provide a fully playable Tabletop Role-Playing Game (TTRPG).
  <embed src="{{ site.baseurl }}/assets/docs/RotDB_Playable_Alpha_V0.5.2.pdf" width="100%" height="600px" type="application/pdf" />
  And this is a makeshift Character Sheet I made from combining the official 3.5e and 5e Character Sheet
  <embed src="{{ site.baseurl }}/assets/docs/RotDBCharacterSheetV2.pdf" width="100%" height="600px" type="application/pdf" />
  I initially got this idea when joined my college's DnD club and started coming up with a character I wanted to play. Of course, never having played DnD, the world building I did for the character didn't match with how DnD actually functioned, especiially how I world built magic.

  I'd say the two biggest changes my system makes is the complete overhaul of how spellcasting works, going from a spell slot system to a mana system, and adding a poise system to combat. I added several custom spells, subclasses, and even new mechanics like ways for players to make their own enchanted items.
  
  One of my personal favorites additions I added is Gastalt Classes, which is basically a way to level up two classes at once.

</details>


<details>
  <summary><h3>Represent: The Video Game</h3></summary>
  Represent(not the final name), is a 2D platform shooter with RPG elements and dystopian sci-fi setting made in the Godot Engine.
  It is still in the very early stages of development, but I am slowly but surely working on a full demo level.
  
  Work In Progress Demo Level

  <video controls width="100%">
    <source src="{{ '/assets/video/Recording_Represent_Test_1.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support the video tag.
  </video>
  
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
</details>