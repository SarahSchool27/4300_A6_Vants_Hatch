Sarah Hatch
April 2026

A vants simulation running on webGPU.
[Gulls library](https://codeberg.org/charlieroberts/gulls) and [vant simulation starter code](https://codeberg.org/charlieroberts/gulls/src/branch/main/demos/2_vants) written by Professor Charlie Roberts. 


For this mini project I developed two new types of vants. At the recommendation of Torin and Ethan I made a vant that moves diagonally. I had orginally not realized the architecture would support non-caridal directions but they seem to work fine even with the rounding that occurs.

The other vant I made simply moves forward and toggles the pheremones in the spot it left behind. I made this to encourgage the diagonal ants to create swirling patterns on the left behind lattice, like I was seeing in Ethan's experiments. I also expanded the spawn area as to the straight traveling ants couldn't move left or right. thus they needed to be spawned across the scene to provide visual interest.

As my vants were heavily inspired by my peers I decided that my third test should be something differnt. What I liked about the above ants were the patterns that came when the diagonal vants came across the striaght pillars. After a little while the screen got very cluttered and the pillars tended to disappear. To combat this, my last feature was a mouse controlled erasure brush. To do this I needed to make a seperate compute shader to handle the phereomone buffer and determine whether it was within a radius of the brush when pushed down. I also added a slider to determine brush size. With these tools the user can now clear sections of the screen to see the helix patterns form again.
