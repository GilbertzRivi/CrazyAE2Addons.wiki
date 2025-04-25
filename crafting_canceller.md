# Crafting Canceller

The Crafting Canceller is a helpful block that watches your ME network for any crafting jobs that have stalled. If a recipe doesn’t make progress for longer than you allow, the Canceller cancels and immediately restarts it, keeping your automation flowing without manual fixes.

To set it up, place the block anywhere in your network and right-click to open its screen. You’ll find a switch to turn the Canceller on or off and a field to enter the maximum stall time (from 15 to 360 seconds). Click "Save" to apply your choices.

When enabled, the block checks all ongoing crafting tasks in the network. If it spots one that hasn’t changed for your chosen time, it cancels that job and reschedules it right away.
