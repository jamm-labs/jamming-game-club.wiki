## Notes by Mick on scanning and resizing 

There are probably many ways of doing this. Here's one way. I had a lot of drawn backgrounds that could be used for games. I did the following steps. 

* Import into Gimp or similar
* Resize for Scratch - ie to 480x360 px
* Export as - choose png as the file type. 
* Start a Scratch project and upload it there as the background

### Using this image in phaser

Start a Phaser project and make it double size 960 x 720 and get the background to match the game size using the following code.

    var sky = game.add.sprite(0, 0, 'sky', 2);
    sky.height = game.height;
    sky.width = game.width; 


