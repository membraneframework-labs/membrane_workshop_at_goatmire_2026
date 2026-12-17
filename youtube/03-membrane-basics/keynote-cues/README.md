# Episode 03 · code slides against the spoken words

For the editor. Each block below is what is said on camera, followed by the code slide that is
on screen while it is said. Switch to a slide on the **bold words** of its block and keep it
until the next switch. The slides come from the Keynote screen recording
(`Screen Recording 2026-12-07 at 17.01.40.mov`); the time next to each slide is where that
slide sits still in the recording.

> **Our module starts with "use** Membrane.Pipeline", which makes it a pipeline.

![code slide 1](code-1.png)

*Slide 1 · screen recording 0:06 to 0:08*

> **The first callback is handle** init, and Membrane calls it once, when the pipeline starts.

![code slide 2](code-2.png)

*Slide 2 · screen recording 0:08 to 0:10*

> **Inside it we describe the** processing graph. "child" adds one element to the pipeline's graph. The first line adds the file source and tells it which file to read. The pipe operator links two elements, so that one of them can pass a media stream to the other. This way, the second line adds the decoder, linked to the source, and the third one adds the audio sink, linked to the decoder.

![code slide 3](code-3.png)

*Slide 3 · screen recording 0:10 to 0:12*

> **Each Membrane callback returns two** things. The first is a list of actions. In case of our handle init, that list holds just one action, spec, with the graph we just described. When the framework gets it, it starts the three elements, links their pads, and the audio starts to flow.

![code slide 4](code-4.png)

*Slide 4 · screen recording 0:13 to 0:14*

> **The second thing the callback** returns is the state of the pipeline. We don't need any in our case, so it will just be an empty map.

![code slide 5](code-5.png)

*Slide 5 · screen recording 0:15 to 0:17*

> One more thing: pipeline needs to get to know when the processing is completed. To have that, **we need to implement one more callback.** When the file source reaches the end of the file, it sends an end-of-stream event down the chain. Each time element receives this event, the framework calls handle_child_end_of_stream callback in the pipeline. In our case, we only care about the sink, because when the end of stream gets there, it means that all the elements we started are done with their processing. So for the sink we return the terminate action, which shuts the pipeline down cleanly. For any other element we return no actions at all.

![code slide 6](code-6.png)

*Slide 6 · screen recording 0:17 to 0:20*

Before the first block the presenter is on camera with no code on screen. Slide 5 stays up through
"One more thing: pipeline needs to get to know when the processing is completed." Slide 6 stays
up until "we return no actions at all", then back to the camera.
