## Designing Components in OnShape

One skill that's useful in robotics is being able to design and model components in CAD software. "CAD" stands for "Computer Aided Design". CAD is used to model mechanical parts and assemblies of parts. It's commonly used to create parts for 3D printing, laser-cutting, water jetting and CNC-ing. CAD can also be used to create models of robots to be imported into motion simulators and path-planners. 

At Northwestern, we primarily use programs called NX and SolidWorks, which you can find on the computers in the shop (and SolidWorks in the Mechatronics Lab). These softwares require licenses and usually take up a large amount of space if you install them on your laptop. So, we'll be using Onshape, which lets you design components in-browser without downloading any programs. 


***

To learn some of the basics of working with CAD, we'll be making custom wheels for our robots. We'll begin by designing the wheels in Onshape, then 3D printing them. 

* First, [make an Onshape account.](https://cad.onshape.com/billing/pickplan) Choose the free plan and request an invite. While the free plan restricts you to five active private documents, you can still have an unlimited number of inactive documents. 

* Next, make a new part in Onshape by clicking the "create" button on the left side of the window. Give it a title along the lines of "tutorial_part". Now, you have a blank Onshape document open. 

* The general workflow for creating parts in CAD is to select a "plane" (top, left, right, etc.), draw and dimension a "sketch" in that plane, then extrude or cut it into a 3D shape. In the upper right hand corner of the window, you'll see a 3D cube with labels such as "top", "left", "right". Clicking on this cube lets you rotate your view of your part. So, if you want to begin your test part by sketching in the "top" plane, rotate your view using this cube to make sure you can see the top plane clearly. 

* To begin sketching, rotate your view appropriately, then select the plane you want to sketch on in the center of your window. Click the "sketch" button from the toolbar on the upper left portion of the window. Use the line, rectangle, circle, and other tools on this toolbar to create the geometry of your sketch. There are many different ways to create any shape you want, so feel free to try different tools and techniques. A good place to start is to make a box or a circle, with a few other boxes or circles inside it. 

* Once you've created the shapes you want, give them dimensions using the dimension tool. It looks like this: |<--->|. Select which lines you want to give dimensions to, then type them in. You can also dimension lines/components with respect to other lines/components, including the origin of your sketch. Keep adding dimensions to your sketch until all your lines have changed from blue to black. This means that your sketch is "fully dimensioned", meaning that all your lines are constrained and defined. 

* Next, we're going to make the sketch 3D. Exit your sketch by clicking the checkmark in the window on the upper left side of the page. You should now no longer be in "editing sketch" mode. We can now use the extrude, revolve, sweep and cut tools from the upper toolbar to make our sketch 3D. To extrude, for example, click the name of the sketch you want to extrude from the list of sketches on the right side of the screen. Then, click the extrude tool. You can choose whether or not you want to extrude it "blind", or with reference to other components. Once you've extruded your part, you can view it from different angles by holding down your right mouse key while you move your mouse around. 

* To edit your sketches, extrusions and cuts once you've made them, double click on their names from the menu on the left side of the screen. To make more complex parts, you'll need to create multiple sketches and 3D geometries from different planes. 

* Try making something more complicated, like a new wheel for your robot, a decoration for your room, or a model of a robot like R2D2. 

<img src="http://blog.gxsc.com/.a/6a00d8349cbbac69e201a73dbc26fb970d-pi" width="400" />
***

If you're interested in learning more about OnShape and how to make more complex components, check out [OnShape's own tutorials](https://www.onshape.com/learn/tutorials). If you're interested in learning more about CAD in general in a more structured setting---check out ME 240 or any of Segal's SolidWorks design courses. 

