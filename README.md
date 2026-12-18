REPLACED VR - v0.1.11
====================

<img width="1024" height="1536" alt="REPLACED VR" src="https://github.com/user-attachments/assets/dda54cc0-4243-468b-9a2d-636364c66b7e" />


Install
-
unzip to game folder, only tested with virtual desktop XR


VIEWS - R3 (right stick click) switches
-
  3D POP-OUT DIORAMA (start view): the scene as a 3D miniature in front of you, seen from the game camera's side,
     tilted like the game camera. Lean in and look around.
     
  GAME CAMERA: you are where the game's camera is (full size, stereo), tilted like it.
  
  Menus / pause: the game's picture on a big screen.

RIGHT STICK (in play)
-
  Up / down    = zoom in / out (diorama: your view towards / away from it; game camera: along the camera)
  
  Left / right = move your view left / right
  
  L3 held + up / down = move your view up / down
  
  Hold R3 0.8 s = zoom / shift of the current view back to 0, and the view taken again from where the game's
  camera is now.  (All saved.)
  
  [View] RightStickMovesView = false gives the right stick back to the game.

CONTROLS (VR controllers)
 -
 <img width="1800" height="1150" alt="Untitled" src="https://github.com/user-attachments/assets/8297557c-e17e-4761-b270-84ec26d7f960" />

  Left grip tapped = LB 
  
  Left grip held + left stick = d-pad
  
  Y held 0.35 s = d-pad down
  
  X + Y = Start
  
  Left grip + Y = Back
  
  L3 = L3
  
  Both stick clicks = re-centre (hold 1.2 s = VR settings menu)

GAMEPAD ONLY  ([Controls] GamepadOnly = true, or in the VR settings menu)
-
  Play with a normal Xbox pad; the headset still tracks your head. Everything on the pad goes to the game as normal,
  except: R3 = diorama / game camera (hold = reset zoom), right stick in play = zoom / view left-right,
  both stick clicks = re-centre (hold = VR settings menu; the pad's stick / A / B work it). The game's rumble goes to
  the pad.

<img width="320" height="320" alt="Untitled" src="https://github.com/user-attachments/assets/cb2a856f-8da2-48aa-9077-2e721e05ac06" />



PICTURE
  Depth of field, motion blur and lens distortion are off in VR (options). [View] PixelArtLook = false turns the
  game's pixelated look off (sharper). Each eye keeps its own frame history in the game's renderer.
  Slow? [General] RenderScale 0.7 (restart).

Disable: to disable Mod rename winhttp.dll to winhttp.dll.bak

[VR Mod Manager](https://github.com/King-EJ/VR-Mod-Manager/releases/tag/VRModManager)

LICENSES
-
Uses Astien's OpenXR bridge. Free, non-commercial.

