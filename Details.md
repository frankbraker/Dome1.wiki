Belin Fieldson [10 hours ago]
Once you've got that Domemaster camera in the scene, you can use Keijiro's awesome spout implementation to make the video available at 4K.


Belin Fieldson [9 hours ago]
Here's a link: https://github.com/keijiro/KlakSpout
GitHub
keijiro/KlakSpout
Spout plugin for Unity. Contribute to keijiro/KlakSpout development by creating an account on GitHub.
 


Belin Fieldson [9 hours ago]
To do that, create a new render texture that is 4096 X 4096. You make a duplicate of the ortho camera which outputs the domemaster spherical view, then set the output of that duplicate to the render texture. Then, add SpoutSender to that camera and set the SourceTexture to that render texture. You can test the Spout implementation if you install Spout and start up the Spout DX11 Receiver.


Belin Fieldson [9 hours ago]
There are other apps which will take in Spout, like Resolume and Touch Designer, plus you can use Unity to take in Spout and make specialized displays.


Belin Fieldson [8 hours ago]
If you want to explore the math which all this was developed from, or use a cubemap, there are other spheremap conversion methods available. The main man for that stuff is here: http://paulbourke.net/ and he's got a bunch of papers published on there.
paulbourke.net
Paul Bourke - Personal Pages
Paul Bourke - Personal and professional information