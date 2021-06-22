# Overview 
Light is a "resource" in that it has a fairly significant effect on the environment. However there are very limited ways  with which a player can control it. The vast majority of light on the planet will be provided by the planet's sun. The main ways light effects the environment is temperature and greenery photosynthesis.

# Day Night Cycle
The planet undergoes a day/night cycle. During day time the sun will cast shadows causing different amounts of light for different areas. Areas with average more or less light can be utilized by the player for different purposes. During night time the moon will provide a small amount of ambient light. This light is not significant for temperature/greenery purposes.

# Underlying Light Computation Algorithm
There are multiple proposals for the algorithm to compute lighting in equilibrium's world, most of which are raytracing algorithms.

The first proposal is fairly standard raytracing. There would be a standard camera that shoots a ray at the height map from each pixel. The ray would then possibly bounce around or just check if its hit by light.

The second proposal is top down, coordinate per pixel raytracing. The idea is to assume an orthoganal totally top down viewpoint. This would remove the need to shoot a ray from the camera to the landscape as it would be assumed that the ray hit the coordinate that lines up with its pixel.

The third proposal is the same as the second, except we offset the display of a ray return in screen space by a number proportional to the terrain height. Basically, if the landscape height under pixel x, y is h, then we display the result from that pixel not at pixel x,y but at pixel x, y+k*h. With h being an arbitrary constant of preference. This should make a fake 3D effect that might be visually pleasing.