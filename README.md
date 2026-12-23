# Chi Feng Chang

**Machine learning engineer working on robotics and spatial memory**  
Los Angeles · Previously at Yahoo · [Calabi](https://github.com/calabi-inc) · [LinkedIn](https://linkedin.com/in/chi-feng-chang)

I want a robot to be able to answer **“Where did I last see the red mug?”** even after it leaves the room.

At Calabi, I work on [RTSM](https://github.com/calabi-inc/rtsm), an open-source spatial memory system for robots. It combines color, depth, and camera pose to build a searchable 3D map. I [tuned the depth filter](https://github.com/calabi-inc/rtsm/commit/f2c5b9c73296ad4ff58b2805a9e7f8e2d7ce30b3) after finding that it was discarding plants when the camera could see the wall through their leaves.

[<img src="https://raw.githubusercontent.com/calabi-inc/rtsm/main/repo_media/rtsm-demo-gif.gif" alt="RTSM demo showing how camera observations become a 3D object map" width="540">](https://youtu.be/abhXsbvOLQg)

[Watch the full demo](https://youtu.be/abhXsbvOLQg) · [Explore the code](https://github.com/calabi-inc/rtsm)

## Testing spatial memory on an RC car

Does remembering where objects are help a robot navigate? I used an [RC car](https://github.com/Vipipi/rtsm-rc-car-agent) to compare runs with and without spatial memory. A phone streams camera data to RTSM, a Python agent plans the route, and an ESP32 controls the motors.

Two other projects make it easier to get sensor data into RTSM.

- [Calabi Lens](https://github.com/calabi-inc/rtsm-arkit-client) streams video, camera pose, and optional LiDAR depth from an iPhone using ARKit.
- [RTAB-Map bridge](https://github.com/calabi-inc/rtabmap-zmq-bridge) streams RealSense color and depth frames from Windows to RTAB-Map in Docker or WSL over ZeroMQ.

## How I got here

In my final year at university, I built a [3D scanner](https://github.com/Vipipi/environmental_scanner) with a stepper motor and a time-of-flight sensor. Back then, I wanted to measure the shape of a room. After years building ML systems at Yahoo, I came back to a question that still keeps me busy. *What should a machine remember about a room once it leaves?*

I’m still a dreamer. I’d love to see robots help clean up contaminated land and pull plastic out of the ocean. For now, I’m working on getting one to remember where it saw the mug.
