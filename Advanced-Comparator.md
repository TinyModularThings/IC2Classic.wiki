The Advanced Comparator is a Upgraded Comparator which adds some old features back again and removes some other features.<br/>

Since the 1.8 Update Minecraft removed the Sidedes for a Comparator. No matter which side you placed it on,<br/>
the Comparator readed always the same values.<br/>
Since IC2C Machines have a lot of Comparator Values to read and people can choose what you want to read the sidedness feature was needed.<br/>

And the AdvComparator was born.<br/>

You can place the AdvComparator on Any Side, and Rotate it into any direction of that side.<br/>
So 24 Possible Rotations overall (instead of 4).     
On top of it there are some efficiency improvements in this version which makes it more serverfriendly then the normal Comparator.<br/>
Only downside is it doesnt search for ItemFrames. So that feature is completly removed.<br/>

On top of it its using a TileEntity Model to render stuff since there is to many Possible cases to make it metadata compatible.

For modders:
This Comparator supports vanilla Comparing but also has a Special Interface which adds sidedness in the [API](https://github.com/TinyModularThings/IC2Classic/blob/master/src/main/java/ic2/api/classic/tile/IAdvancedComparatorProvider.java)
