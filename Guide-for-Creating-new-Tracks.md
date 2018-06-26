TODO:still needs more updating
<pre>
To create a new playable track in the game you will need to create the following GameObjects:

GameContext.cs 
-Controls various administrative aspects of the game
	params:
	StartingSequence.cs
	PlayerRacer.cs 	(player character)
	Track.cs		(main track script)

PlacementManager.cs
-Needed to keep track of each players' last checkpoint and who is in which place	
	
CheckPointGenerator.cs
-Will run on game start and automatically mark every 20th(configurable) trackpoint as a checkpoint from the 1st one. On branching tracks for a given branch you will have to add the first checkpoint when the branching part is over to the nextValidCheckPoints array of the first checkPoint before the branching part.

Canvas
-Houses all of the UI components (found in GameObjects/Common)
	StartingSequence.cs
	-needed for displaying the 3..2..1.. GO message
	
	PauseMenu tag:PauseUI
	Contains the Pause menu UI components
	
	Placement 
	-Uses PlacementUI.cs to display current place of racer
		params:
		PlayerRacer.cs (player character)
		
	Speed 
	-Uses MPHUI.cs to display current speed of racer
		params:
		PlayerRacer.cs (player character)
		
EventSystem
-Important for using the UI (found in GameObjects/Common)

Track.cs (name "Track")
-Parent track gameobject (make sure the scale is 1,1,1 !)
	params:
	TrackPoint.cs	(empty script object used to be copied many times)
	TrackName (string)
		MUST match a location Assets/Prefabs/Tracks/<TrackName>/TrackData.xml
	BaseWidth 
		Description on how to get this number in below section. Never use 0!
	StartingPoint (Vector3)
		Used when generating TrackPoint instances to tell where the start of the track is.
                WARNING: Always put the finishLine Prefab BEFORE the highest numbered checkpoint. They count downward from there.
		
	Track (mesh filter)

	Track (mesh collider) tag:ground layer:ground
	
	Sides (mesh filter)
	
	Sides (mesh collider) tag:CollisionWall layer:WallColliders
	
	Include checkpoints, starting lines, boost panels and what ever else you want grouped with the track here!
	

PlayerRacer.cs	tag:player
-LOTS of params to tweak if desired
-Add rigid body and box collider as trigger

	Ship (name "Ship") (Mesh renderer of ship)
	
	Camera (for main character) tag:MainCamera
	-put at position 0,10,-20 relative to PlayerRacer

boostpanel.cs tag:BoostPanel
	
Important Guidelines for creating the track in blender:
	1)Make track along bezier curve with array & curve modifiers 
		-Alt+s to scale	
		-Alt+t to tilt track
	
	2)Use this to make Track and Side colliders and mesh filters
	3)Make sure it takes up the base 20x20 grid. It will need to be scaled in all directions by 60-90 in Unity
	4)Create TrackData.xml in Assets/Prefabs/Tracks/<track name>/TrackData.xml. Use Assets/Scripts/Util/Python/BlenderExportCurveVerts.py
		i) Make copy of spline object
		ii) Alt + C -> convert curve to mesh
		iii) Select new mesh in object mode
		iv) Run createPointsXML(bpy.context.active_object.data) in the text editor 
		v) Select the bezier curve in object mode
		vi) Run createWidthXML(bpy.context.active_object.data) in the text editor
	5)Find basewidth for the Track.cs
		i) Use blender ruler to calculate width of track at a spot where it hasn't been scaled (with Alt+s)
		ii) Multiply this by the amount the track has been scaled in x/y/z
	
</pre>