# debate 
ai running locally in browser for infinite debates 

https://github.com/user-attachments/assets/565c0303-2dff-4320-93a0-c57c476801e9

Try it out here: https://rohanadwankar.github.io/debate/

Loading the model into the browser should take ~1 minute but subsequent visits should take ~1 second.
This means that if you download the HTML file and load the model once, on subsequent visits you can use the AI offline.
Inference times will depend on local hardware and require WebGPU since the model is running purely in the browser without an external server.

The video and voice of the debaters is inspired by the legendary [Mongo DB Is Webscale meme](https://knowyourmeme.com/videos/29985-xtranormal).
The video (./video.webm) is just a muted loop of that video. The way we make sure that the video time matches when the 2 AIs are speaking is that we know that first cat is speaking from 0:00 to 1:15 and the second cat is speaking from 1:15 to 2:31. So we just cut back and forth so that when the AI is done speaking it switches to the other cat.
The voice is an old simple algorithm that sounds very robotic and runs purely in the browser just like the video. there is an option in the footer to change to a more moden one. 

This page defaults to using Llama 3.2 but in the footer section you can toggle to whichever models MLC supports. 

The question defaults to Rust is the greatest language of all times and solves all problems.
The first AI believe they 100% aggree with this statement and will infinitely defend it.
The second AI beleives they 100% disagree and will inifintely debate it.
The AI's have different internal memories (when context is passed back it labels themselves as you said, and the other ai as your opponents said) so the prompt to the LLM is differnt for the different cats.
You can change the question to anything using the text entry bar at the top.


